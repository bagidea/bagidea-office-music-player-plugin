# 🎵 BagIdea Office — Music Player Plugin

A real, installable [BagIdea Office](https://github.com/bagidea/bagidea-office)
plugin and a **worked example** for plugin authors. It plays audio right in the
office overlay, with a playlist you (or an agent) can control.

- Play / pause, next / prev, loop, volume
- Upload tracks (`.mp3 / .ogg / .wav / .m4a`); **Winamp-style multi-select** to
  bulk-delete (click / Shift-click / Ctrl-click, `Del` to remove, double-click to play)
- Track names in **any language** (Thai, CJK, …) — no more mangled filenames
- A seek bar backed by **ranged audio streaming** (scrub anywhere)
- Agents can drive it: `play`, `pause`, `next`, `loop`, `volume`, `remove`, `status`
- Live WebSocket sync — when an agent changes the track, the open panel updates

> Built on the [BagIdea Office plugin template](https://github.com/bagidea/bagidea-office-template).

---

## Install

```bash
bagidea plugin install https://github.com/bagidea/bagidea-office-music-player-plugin
```

(or paste the URL into the 🧩 **Plugins** panel → **Install**). Drop audio files
via the panel's **➕ Add**, or straight into `plugins/music/tracks/`. Remove with
`bagidea plugin remove music`.

---

## What to learn from it

| File | The pattern it shows |
|---|---|
| `plugin.json` | A manifest with **multiple agent commands**, each with `args` + `desc`. |
| `index.js` | Real `ctx` use: `ctx.pluginDir` (bundled `tracks/`), `ctx.dataDir` (persisted state), `ctx.broadcast` (live panel sync). Custom routes incl. **HTTP Range audio streaming** and a **raw-body upload** (`readBodyRaw`). |
| `panel.html` | The office dark theme, a single `BASE` path, a flex-column layout where **only the track list scrolls**, and a `WebSocket` listener so an agent's actions reflect instantly. |

Drive it from an agent:

```bash
curl -s -X POST http://127.0.0.1:8787/plugin/music/cmd \
  -H "content-type: application/json" -d '{"cmd":"loop","args":"on"}'
```

---

## Build your own

Fork this (or the [template](https://github.com/bagidea/bagidea-office-template)),
edit the files, and reload while developing:

```bash
curl -s -X POST http://127.0.0.1:8787/plugins/reload -H "x-bagidea-ui: 1"
```

Full spec — `ctx` API, routes, streaming, agent integration — is in the office
repo: **[docs/guide/plugins.md](https://github.com/bagidea/bagidea-office/blob/main/docs/guide/plugins.md)**.

## License

MIT — see [LICENSE](LICENSE).
