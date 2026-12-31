# vamp_pagination

Blood 0.0.24 package for named Pagy-style lists. Use forward keysets for changing data and numbered pages for short lists with a known count. The package has no runtime effects.

## Install

The CLI skips the [local setup](https://github.com/VampiricHQ/web/blob/main/CONTRIBUTING.md#extension-setup) prompt because [setup.blood](setup.blood) declares no tasks. Supply a stable sort order for each list.

Run from a generated Vampiric app with Blood 0.0.24.

```sh
blood pkg add github:VampiricHQ/vamp_pagination@v0.0.1
vamp check
vamp test
```

For a vendored alternative, copy the package's `package.blood`, `pagination.blood` and `navigation.blood` to `vendor/vamp_pagination/`. Add `"vendor/vamp_pagination"` to the generated app's `workspace.blood` members and `Dep { name: "vamp_pagination", caps: [] }` to the app's `package.blood` dependencies. Run `blood pkg lock`, `blood check` and `blood test` in the app. To work on this package itself, run `blood check && blood lint && blood test` here.

## A task list

In `app/models/task.blood`, keep authorization and ordering together. This example assumes a user authorized to see every task in one organization. For narrower permissions, include the same visibility predicate on every page. Store UTC timestamps in one fixed-width format with microseconds. Use an index on `(organization_id, created_at, id)`.

```blood
@derive(sql.Row)
priv struct Task { id: str, created_at: str, title: str }

priv fn task_position(row: Task) -> vamp_pagination.Cursor {
    vamp_pagination.Cursor { value: row.created_at.clone(), id: row.id.clone() }
}

priv fn visible_tasks(org: str, window: vamp_pagination.Keyset) -> Vec<Task>
    needs { sql.Db } fails { sql.Error } {
    let scope = sql.where_all([
        sql"organization_id = $org",
        sql.opt(window.after, |c| sql"(created_at, id) < (${c.value}, ${c.id})"),
    ])
    sql"SELECT id, created_at, title FROM tasks $scope
        ORDER BY created_at DESC, id DESC LIMIT ${window.fetch}".query_as<Task>()?
}
```

In `app/controllers/tasks.blood`, supply the organization from authenticated request context. Ask for one extra row to detect whether another page exists. `finish` removes that extra row and uses the last visible task for the cursor.

```blood
priv fn tasks_index(req: http.Request, org: str) -> http.Response needs { sql.Db } {
    if req.query().len() > 4096 { return http.Response.status(400) }
    let raw = std.bytes.to_str(req.query()) ?? return http.Response.status(400)
    let fields = http.parse_query_pairs(raw) ?? return http.Response.status(400)
    let window = vamp_pagination.keyset(fields, key: "tasks_page") ?? return http.Response.status(400)
    let rows = visible_tasks(org, window) ?? return http.Response.status(500)
    let links = vamp_pagination.finish(window, mut rows, task_position) ?? return http.Response.status(500)
    return http.Response.html(200, render_tasks(rows, links) ?? return http.Response.status(500))
}
```

In `app/views/tasks.blood`, supply a local route path without a query or fragment. To keep a search or another list's position, pass its allowed decoded key/value pairs as the third argument to `navigation`. The helper encodes the values, replaces the current list's page key and escapes translated text.

```blood
priv fn render_tasks(rows: [Task], links: vamp_pagination.Links) -> html.Html fails { html.Error } {
    let items: Vec<html.Html> = []
    for row in rows { items.push(html"<li>${row.title}</li>") }
    let nav = vamp_pagination.navigation(links, "/tasks", [], label: "Tasks", next: "Older tasks")?
    html"<ul>${html.Html.concat(items)}</ul>$nav"
}
```

The cursor is reversible base64url text. Anyone can modify it. Bind both values as query data, validate typed values in the model, and keep sensitive fields out of URLs. A cursor carries no authority. Use a unique final sort key and reverse the comparison for ascending order. Existing Pagy cursor URLs need a fresh first page.

## Numbered pages

For separate agenda and task lists, use `vamp_pagination.offset(fields, agenda_count, key: "agenda_page", limit: 20)?`. Bind `page.limit` and `page.offset` in the same scoped, stably sorted query used for the count. Pass `page.links` to the view. Page one of an empty list is valid. The offsets stop at 100,000 even if `page.pages` is higher.

Both modes default to `page` and 50 visible rows, allow sizes 1 through 100, and reject duplicate page parameters. The app chooses keys, limits and filters. Malformed or out-of-range input fails with `PageError` before the list query.
