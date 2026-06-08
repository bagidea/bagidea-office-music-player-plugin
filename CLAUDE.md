# Working on this plugin — notes for Claude

This repo is a **BagIdea Office plugin**: the Music Player. It's also meant as a
reference example. This file gives you the conventions; defer to the office's
`docs/guide/plugins.md` for the complete spec.

## This plugin in one breath
`index.js` holds the authoritative player **state** (index, playing, volume,
loop) persisted to `ctx.dataDir`, with the playlist read from `ctx.pluginDir/
tracks/`. Audio actually decodes in `panel.html` (the webview); the server just
streams bytes. Three custom routes: `state` (snapshot), `track` (audio with
**HTTP Range** so the panel can seek), `upload` (raw file body via
`readBodyRaw`). Every mutation calls `push()` → `ctx.broadcast({type:
"plugin.event", plugin:"music"})` so the open panel stays in sync — that's why
an agent command updates the UI live.

When extending: add a command to `onCommand`'s switch + list it in
`plugin.json`; broadcast a `plugin.event` after any state change.

## Plugin shape (general)
A folder with `plugin.json` at its root, plus optional `index.js` and
`panel.html`. Installed at `plugins/<id>/`; loaded by the office daemon.
- **`plugin.json`** — `id`, `name`, `version`, `description`, optional `panel`,
  and `commands: [{name, args, desc}]` (surfaced to every agent). Don't set
  `"core": true` — that's reserved for the office's own bundled plugins.
- **`index.js`** — `module.exports = (ctx) => ({ onCommand?, routes? })`.
  - `onCommand(cmd, args, reply)` handles `POST /plugin/<id>/cmd {cmd,args}`;
    call `reply(obj)` exactly once.
  - `routes` = `{ name(req,res,{readBody,readBodyRaw}) {} }` at `/plugin/<id>/<name>`.
    Write to `res` yourself for JSON / binary / streaming.
- **`panel.html`** — rendered in the overlay; fetch your routes with a single
  `BASE` const; keep the dark theme (`#0c1322` / `#5ec8ff`); listen on
  `ws://127.0.0.1:8787/ws` and re-read state on your own `plugin.event`.

## `ctx`
`ctx.reg` (registry, READ), `ctx.saveReg()`, `ctx.feed(text, agentId?)`,
`ctx.broadcast(event)`, `ctx.runClaude(agentId, prompt, opts?)`, `ctx.dataDir`
(private storage), `ctx.pluginDir` (bundled files), `ctx.daemonDir`,
`ctx.manifest`, `ctx.log(msg)`.

## Reload while developing
`curl -s -X POST http://127.0.0.1:8787/plugins/reload -H "x-bagidea-ui: 1"`

## Rules
- stdlib only (`fs`/`path`); no external npm packages.
- Validate `args`; one command → one `reply()`.
- Keep state in `ctx.dataDir`, bundled media in `ctx.pluginDir`; never hard-code paths.
- Don't touch other plugins' folders or office files destructively.
