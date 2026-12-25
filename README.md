# Chat-Frontend

Standalone web frontend of the ReadyArt chat — the roleplay & assistant chat interface built
for our [exllamav2 fork](https://github.com/Ready-Art/exllamav2-Fork) /
[tabbyAPI fork](https://github.com/Ready-Art/tabbyAPI-Fork), released as a **pure static browser
app**. No backend, no build step, no runtime dependencies: host these files on any static file
server and every visitor connects to **their own** TabbyAPI / OpenAI-compatible server from the
login card.

Live instance: **https://fe.ready.art/chat**

## How it works

- **Local-first & private.** All chats, characters, lorebooks, knowledge and keys live in the
  visitor's browser (IndexedDB), namespaced per server URL + key. The hosting server never sees
  chat content or keys — it only serves static files.
- **Bring your own endpoint.** The login card's *Connect to server* takes a Base URL + API key
  (optional model). Chat requests go straight from the browser to that URL. A public BeaverNet
  login (or anonymous BeaverNet-only mode) is also offered.
- **Fork detection.** When the endpoint is detected as the ReadyArt tabbyAPI fork (public
  `/web/info` probe), fork-only sampling features are kept (antislop ban-regex, response prefix,
  reasoning budget, logprobs); generic OpenAI-compatible servers get the standard text fields.
- **HTTPS strongly recommended.** The service worker (offline shell / PWA install) requires a
  secure context. On plain HTTP the chat still works, just without the worker. An HTTPS page can
  only call `https://` endpoints (mixed content).
- **CORS.** The tabbyAPI fork sends permissive CORS headers
  (`Access-Control-Allow-Origin: *`), so browser-direct login works out of the box. If your
  endpoint sits behind another reverse proxy, make sure it passes the backend's CORS headers
  through and admits your visitors.

## Features

- **Roleplay mode** — characters, personas, lorebooks with semantic activation (embeddings when
  the server provides them, keyword-only otherwise), dynamic emotions, Scene Cast continuity
  tracking, next-action choices, dice rolls, story continuation summaries, transcript export.
- **Scenario Builder** — one idea (or a 🎰 **Chaos Gacha** rarity-tiered random pull) becomes a
  ready-to-play chat: world timeline & factions, opening scene, detailed lorebook, full cast,
  optional point-buy **CYOA** build (locked at creation, leftover points spendable mid-story),
  optional **RPG mode** sheet and a higher-power **patron** that issues quests as the story runs.
- **Assistant mode** — general chat with agentic tool use via MCP servers, a file sandbox and
  knowledge-base grounding (server-side extras require a same-origin TabbyAPI login).
- **Images** — ComfyUI-gated portraits, emotion sprites, scenes, backgrounds, auto avatars and
  per-reply scene images (line-art or illustration style). These need the built-in server's
  ComfyUI proxy; browser-direct endpoints are text-only.
- **Library & portability** — SillyTavern-compatible character card import/export (JSON + PNG
  with embedded `chara`), lorebook import/export, full JSON backup/restore, themes, installable
  PWA with offline shell.

## Layout

Paths must stay identical — the app references absolute `/web/static/…` URLs:

| File in this repo   | Served at        |
|---------------------|------------------|
| `chat.html`         | `/chat`          |
| `sw.js`             | `/sw.js` (root scope) |
| `web/static/…`      | `/web/static/…`  |

## Deploy (nginx)

Add to your server block (HTTPS recommended):

```nginx
# Chat page
location = /chat {
    alias /var/www/chat/chat.html;
    default_type text/html;
    add_header Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; media-src 'self' blob:; connect-src 'self' https://net.beaverai.org https: http:; frame-ancestors 'none'; base-uri 'self'; form-action 'self'" always;
    add_header X-Content-Type-Options nosniff always;
    add_header X-Frame-Options DENY always;
    add_header Referrer-Policy no-referrer always;
    add_header Cache-Control no-store always;
}

# Static assets (nginx mime.types handles .js/.css/.json/.png)
location /web/static/ {
    alias /var/www/chat/web/static/;
    add_header X-Content-Type-Options nosniff always;
    add_header X-Frame-Options DENY always;
    add_header Referrer-Policy no-referrer always;
    add_header Cache-Control no-store always;
}

# PWA service worker — needs root scope
location = /sw.js {
    alias /var/www/chat/sw.js;
    default_type application/javascript;
    add_header Service-Worker-Allowed "/" always;
    add_header X-Content-Type-Options nosniff always;
    add_header Cache-Control no-store always;
}

# Convenience: site root → chat
location = / {
    return 302 /chat;
}
```

No `/v1` proxy is needed — the site is disconnected from any backend by design. Only proxy
`/v1` if you later want the built-in server-side extras (image gen, MCP, TTS, embeddings);
those work same-origin only.

## Local preview

Any static server works if `/chat` maps to `chat.html`, e.g.:

```bash
python3 - <<'PY'
import http.server
class H(http.server.SimpleHTTPRequestHandler):
    def do_GET(self):
        if self.path.split("?")[0] == "/chat":
            self.path = "/chat.html"
        super().do_GET()
http.server.ThreadingHTTPServer(("127.0.0.1", 8080), H).serve_forever()
PY
```

Then open http://127.0.0.1:8080/chat and connect to your server.

## Updating

The canonical source is `endpoints/web/static` in
[tabbyAPI-Fork](https://github.com/Ready-Art/tabbyAPI-Fork) (branch `ReadyArt`). To refresh this
repo, re-copy: `chat.html`, `sw.js`, `chat.css`, `theme.js`, `register-sw.js`, `manifest.json`,
`icons/`, `chat/` — keeping the layout above. Releases bump the `?v=` cache-bust strings and the
service-worker `VERSION`; visitors pick up changes via the network-first service worker or a
hard refresh.

## License

AGPL-3.0 — see [LICENSE](LICENSE).
