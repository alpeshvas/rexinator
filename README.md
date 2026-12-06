# rexinator

A Raycast extension for jumping to projects in [Rex](https://superlogical.com/rex): show the
session a project is running in, or start it. The Rex counterpart of
[cmuxinator](https://github.com/alpeshvas/cmuxinator)'s Raycast extension.

<img src="metadata/demo.gif" alt="Typing rex in Raycast, opening Rex Projects, picking a running project" width="760">

- **Open Rex Project** `<project>` – shows the Rex session running the project, or starts it.
  Give this command the alias `rex` in Raycast so `rex dex` does what you expect. Unique
  prefixes work, and `-`/`_` are interchangeable (`rex dex-play` → `dex_playground`).
- **Rex Projects** `[project]` – lists every project with its live session, plus actions to
  show it, start it, start another session, or open `init.lua`. With an argument that
  uniquely names a project it skips the list and opens it directly.

<img src="metadata/projects.png" alt="Rex Projects in Raycast: running projects on top with their session ids, the rest listed as not running" width="743">

Raycast text arguments have no autocomplete, so suggestions come from the list: when
**Open Rex Project** gets a name that matches nothing or several projects, it opens
**Rex Projects** pre-filtered with what you typed instead of failing.

## What a project is

There is no project file format. A project is any `rex.action` in `~/.config/rex/init.lua`
with `category = "Projects"` that creates a session labelled with the action's own name:

```lua
rex.action{
  name     = "dex",
  title    = "Open dex",
  category = "Projects",
  run      = function()
    local r, err = rex.call("session.create", { label = "dex", initial_windows = { ... } })
    if err ~= nil then error(err, 0) end
    return { session_id = r.session_id }
  end,
}
```

That label is how a running project is recognised: a project is running when a session
carries its name. The list comes from `rex actions --json`, running sessions from
`rex ls --json`, and a project is started with `rex do <name>`. The title, minus a leading
"Open ", is what the list shows.

## Bringing Rex to the front

Showing a session uses Rex's AppleScript `show` command followed by `activate`, so the first
run makes macOS ask whether Raycast may control Rex; allow it. If that is refused, the
extension falls back to `rex -C <app> do session.select`, which only works with
**Remote Control** turned on in Rex Settings → General.

The `rex` binary is auto-detected at `/opt/homebrew/bin/rex`, then inside `Rex.app`;
override it in the extension preferences. Failures are logged to
`~/Library/Logs/rexinator-raycast.log`.

## Development

```sh
npm install
npm run dev      # imports the extension into Raycast and rebuilds on change
npm test
npm run lint
```
