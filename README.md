# ReadyArt Chat — Frontend

A rich, **local-first** browser chat for roleplay and agentic assistant work, built for the
[ReadyArt ExLlamaV2 fork](https://github.com/Ready-Art/exllamav2-Fork) and
[ReadyArt TabbyAPI fork](https://github.com/Ready-Art/tabbyAPI-Fork) — and released here as a
**pure static web app**.

No backend. No build step. No runtime dependencies. Host these files on any static file server
and every visitor connects to **their own** TabbyAPI / OpenAI-compatible endpoint from the login
card. The host only ever serves static files — it never sees a chat, a character, or a key.

> Vanilla ES modules, one HTML page, a service worker for offline/PWA. Everything lives in the
> visitor's browser (IndexedDB). Works against the ReadyArt forks for the full feature set, and
> degrades gracefully to standard text chat against any OpenAI-compatible server.

---

## Table of contents

- [Quick start](#quick-start)
- [The three modes](#the-three-modes)
- [Roleplay](#roleplay)
- [Assistant & Agentic](#assistant--agentic)
- [Open-Terminal: a real computer for your agent](#open-terminal-a-real-computer-for-your-agent)
- [Replies: fork, regenerate, continue, inspect](#replies-fork-regenerate-continue-inspect)
- [Macros, commands & side chat](#macros-commands--side-chat)
- [Encrypted cloud sync (post-quantum)](#encrypted-cloud-sync-post-quantum)
- [Images](#images)
- [Knowledge base](#knowledge-base)
- [Generation control](#generation-control)
- [Ways to connect](#ways-to-connect)
- [Privacy, portability & themes](#privacy-portability--themes)
- [What needs the built-in server](#what-needs-the-built-in-server)
- [Hosting it yourself](#hosting-it-yourself)
- [Project layout](#project-layout)
- [Relationship to the forks](#relationship-to-the-forks)
- [License](#license)

---

## Quick start

1. Serve the files so that `/chat` maps to `chat.html` and `/web/static/…` maps to `web/static/…`
   (see [Hosting it yourself](#hosting-it-yourself) for a ready nginx block and a one-liner local
   preview).
2. Open `/chat`, pick a login mode, and connect to your endpoint.
3. Create a character and start roleplaying — or switch to **Assistant** / **Agentic** for tool-using
   chat.

That's it. There is nothing to install on the server and no database to run.

---

## The three modes

A top-bar switch flips the whole app between three purpose-built workspaces, each with its own chat
list, sidebar library and settings panels:

| Mode | For | Highlights |
|------|-----|-----------|
| 🎭 **Roleplay** | Character-driven storytelling | Characters, personas, lorebooks, scenes, Scenario Builder, Isekai, Gamer System, reputation, dice, emotions, Scene Cast, story continuation |
| 🤖 **Assistant** | General questions, code, agentic tasks | MCP tools, Open-Terminal terminal/browser/files, knowledge grounding, tool cards |
| 🛠 **Agentic** | Autonomous tool-using runs | Everything in Assistant, plus an Agent setup tab, a quick-control bar, and delegatable **subagents** |

All three share the same generation engine, samplers, encrypted sync, themes and reply actions.

---

## Roleplay

A full storytelling studio, not just a chat box.

### Characters, personas & lorebooks
- **SillyTavern-compatible character cards** — import/export JSON and PNG cards with the embedded
  `chara` chunk. Description, personality, scenario, first message, example dialogue, avatar, name
  color, and optional auto-generated avatars.
- **Personas** — reusable user identities (name, description, avatar) you can swap per chat.
- **Lorebooks / world info** — keyed entries with insertion order and depth, recursive activation,
  and **semantic activation** (embeddings when the server provides them, keyword matching otherwise)
  so the right lore surfaces at the right moment without stuffing the prompt.
- **Universes** — group chats by shared world; the sidebar nests them.

### Scenario Builder
Turn a single idea into a ready-to-play chat. The builder generates, in passes:
- a **world** (genre, tone, a timeline of events, and factions with goals/methods/leaders/secrets),
- an **opening scene**,
- a detailed **lorebook**,
- a full **cast** of characters,
- optional **CYOA**, **RPG** and **patron** scaffolding (below).

It has effort levels, retries on empty replies, and a builder-only API selector so generation can
run on a different endpoint than your chat.

### Chaos Gacha 🎰
Prefer surprise? A **rarity-tiered random pull** seeds the build instead of an idea — weighted tiers
roll a premise, and the builder composes it into a world. It stacks with the point-buy CYOA below.

### Point-buy CYOA
An optional **choose-your-own-adventure build sheet** (premise, origins, difficulties, powers, perks,
complications). You spend a point budget at creation; the build is **locked** once the chat starts,
and any **leftover points stay spendable mid-story**.

### RPG mode & patron
- **RPG sheet** — stats, quests, inventory, NPCs and a log, maintained as the story runs.
- **Patron** — an optional higher-power entity that **issues quests** on a cadence while you play.

### Isekai mode 🌀
An opt-in **text-adventure system** (its own tab, beside RPG): you are torn from an ordinary life
and dropped into a preset world at a moment of **extreme peril**, fighting for your life. Your
**persona** plays the lead — name and description, never a preset character.

- **12 preset worlds** (Marvel, Pokemon, DC Universe, High School DxD, Worm, Fate/Stay Night, Neon
  Genesis Evangelion, Trigun, Bleach, Star Wars, One Punch Man, or an original Random World) and
  **one of five hidden powers** (Super Strength, Super Speed, Invulnerability, Invisibility,
  Flight) — rolled for you, or pick/re-roll in the panel.
- **⚡ Begin** generates the opening: a random moment of intense danger, an in-world **identity**
  and a **starting goal** (which becomes your first quest). **Amnesia** is on by default — you
  remember your name and nothing of your past life.
- **The power is latent** — unknown to your character until a moment of dire need awakens it. A
  short post-reply pass detects the awakening (or reveal it manually); the reveal never re-prefills
  the prompt cache.
- **Chaos fate** — a 1-in-100 roll (configurable, 0 = off) on every action you send; a hit commits
  a binding, world-appropriate catastrophe that makes things dramatically worse — but the story
  keeps moving and the choice stays yours.
- **Health & inventory** are tracked by the RPG engine (an isekai-flavored sheet is armed
  automatically when RPG mode is off). Forks and story continuations carry the whole setup.

### Gamer System mode 🎮
The classic **"Gamer"** system: reality runs on game rules for your persona alone. A private
**System** interface — only you can see it — overlays the story, and it stacks with Isekai, CYOA,
gacha, patron and dice.

- **Status screen** — HP/MP, STR/DEX/INT/VIT/WIS/LUK, level & XP, unspent stat points, skills,
  quests and inventory, with a read-only **📊 Status window**. A Gamer sheet is armed automatically
  when RPG mode is off; an existing sheet (e.g. Isekai's) just gains the missing stats.
- **Engine-owned progression** — the story reports XP; the client derives levels, grants **+3 stat
  points per level**, and the System announces the level-up in the next reply. Allocate points
  in-story ("put 2 into STR").
- **Skills that grow with use** — acquired through practice, observation or instruction;
  proficiency carries into level-ups. Editable manually, tracked automatically.
- **System notifications** — bracketed alerts (`[System: …]`) render as styled interface boxes:
  quests, loot, skill gains, warnings. Five System voices (neutral/snarky/cold/cheerful/ominous)
  and a custom name; a **private HUD** toggle keeps NPCs from perceiving it.
- **Cache-safe** — progression rides an ephemeral state note; the prompt prefix never re-prefills
  as you level. Forks and story continuations carry your progress.

### Reputation tracker ⭐
An optional layer on the **whole chat** — how the world sees your persona. Works on its own (RPG
mode off) or alongside everything else; changes ride the same single post-reply engine pass.

- **Fame & infamy** global tracks plus **faction standing** (-100..100) with tier ladders:
  Hated → Hostile → Wary → Neutral → Friendly → Honored → Revered → Exalted (fame: Unknown →
  Legendary; infamy: Nobody → Legendary).
- **Standing shapes behavior** — hostile factions refuse, overcharge or hunt you; friendly ones
  offer discounts, introductions and quests. Deeds spread as rumor; secrets can surface later.
- **One-click seed from the Scenario Builder's world factions**; new factions the story
  establishes gain tracks automatically. Personal NPC dispositions stay on the RPG sheet —
  reputation is the faction-level layer.
- **Standing bars + tier badges**, a track editor and a change log in the Reputation tab.
  Cache-safe: standings ride an ephemeral note, so the prompt prefix never re-prefills as your
  reputation shifts. Forks and story continuations carry it.

### Dice, emotions & continuity
- **Dice rolls** — DnD-style checks with a dice tray, auto-roll option, and outcomes that feed the
  narration.
- **Dynamic emotions** — per-character emotion state with optional sprites and inline emotion tags.
- **Scene Cast** — automatic continuity tracking (plan, character states, events) to keep a long
  story coherent.
- **Next-action choices** — clickable suggested actions on the latest reply.
- **Narration mode** — toggle narrator-style prose vs. in-character dialogue.

### Long-story management
- **Story continuation** — near the context limit, the whole story is summarized into a continuity
  summary and carried (with the recent scene) into a fresh sub-chat, keeping the narrative coherent
  as it grows. Offered automatically at ~75% context.
- **Compaction** — an opt-in alternative that summarizes older messages in place.
- **Display rules** — regex transforms applied to rendered output (without touching what the model
  sees).
- **Transcript export** — download the conversation.

---

## Assistant & Agentic

### Agentic tool use (MCP)
Connect your own **MCP servers** (Streamable HTTP or legacy SSE) in ⚙ → Tools. Their tools become
available to the assistant, which calls them automatically while answering. Each call renders as a
**tool card** — arguments, result, exit code, file **diffs**, and inline images — with syntax-
highlighted, copyable code blocks in replies. Tool rounds are capped per reply, and a Stop button
cancels generation and pending calls.

MCP calls are proxied by the built-in TabbyAPI server (per-key `allow_mcp` grant), so no CORS setup
is needed on the MCP server.

### Subagents (Agentic mode)
Define delegatable specialists. Each enabled subagent injects a `subagent__<name>` delegate tool the
main agent can call. A subagent runs **single-shot** or as its own **capped agentic loop**, on
BeaverNet or a Custom OpenAI endpoint, with its own key and an auto-detected model. A one-click
**coding specialist** example is included that drives Open-Terminal tool calls.

### Knowledge grounding
Attach a knowledge base (below) to ground replies in your documents, with semantic retrieval or
full-context injection.

---

## Open-Terminal: a real computer for your agent

[Open-Terminal](https://github.com/open-webui/open-terminal) is a self-hosted "computer for AI
agents" (shell, files, headless browser). The chat reaches it **browser-direct over REST + WebSocket**
— one server, no MCP wrapper process — as a dedicated connection type alongside generic MCP servers.

- **Terminal** — a *real* interactive shell, not a command box. A PTY over WebSocket rendered by
  **xterm.js**: live output, arrow keys, Tab completion, Ctrl+C, and full-screen programs (`vim`,
  `top`, `less`) all work. Sessions are created/listed/ended over REST; the socket survives panel
  re-renders and reconnect replays retained history.
- **Browser** — open URLs in a shared Chrome tab, view screenshots (click to enlarge), switch tabs.
- **Files** — a file browser: view, edit, rename, delete, new file/folder. The assistant's
  `display_file` calls open files here automatically.

The assistant shares the same shell/files/browser, so you can watch it work and take over at any
time. Setup: run one Open-Terminal REST server, allowlist your chat origin via
`OPEN_TERMINAL_CORS_ALLOWED_ORIGINS`, and add it in ⚙ → Tools as "Open-Terminal (REST + WebSocket)".
The terminal WebSocket needs `proxy_http_version 1.1` on any reverse-proxy hop.

---

## Replies: fork, regenerate, continue, inspect

Every reply carries a row of actions:

- **⑂ Fork** — branch a **fresh chat** carrying the entire history **up to and including** that
  reply, with the same characters/settings. Explore an alternative direction without touching the
  original. Works in every mode.
- **↻ Regenerate** — re-roll the last reply (rewinds the whole agent turn in Assistant/Agentic).
- **⏵ Continue** — extend the last reply.
- **✎ Edit / 🗑 Delete** — rewrite or remove any message.
- **⧉ Copy**, **🔊 Read aloud** (TTS), **📊 Token logprobs** inspector.

---

## Macros, commands & side chat

A two-layer macro engine plus a `/btw` side conversation.

### Template macros (`{{…}}`)
SillyTavern-style, case-insensitive substitution in character cards, the system prompt, lorebook
entries, and your messages:

- **Identity / fields:** `{{user}}`, `{{char}}`, `{{group}}`, `{{persona}}`,
  `{{description}}` / `{{personality}}` / `{{scenario}}` / `{{appearance}}`, `{{model}}`.
- **Time:** `{{time}}`, `{{date}}`, `{{weekday}}`, `{{isotime}}`, `{{isodate}}`,
  `{{datetimeformat:YYYY-MM-DD HH:mm}}`.
- **Randomness / dice:** `{{random:a,b,c}}` (or `{{random::a::b}}`), `{{pick:…}}`,
  `{{roll:1d20+5}}` (uses the dice engine).
- **Context:** `{{input}}`, `{{lastMessage}}` / `{{lastUserMessage}}` / `{{lastCharMessage}}`,
  `{{idle_duration}}`.
- **Formatting:** `{{newline}}`, `{{trim}}`, `{{// hidden comment}}`.

**Cache-safe by design:** *static* macros expand everywhere; *dynamic* macros (time/random/roll/…)
expand in your messages and freeze into history, but stay literal in the cached system prefix — so
the append-only prompt cache is never re-prefilled. In Assistant/Agentic mode, macro expansion is
**opt-in** (a toggle in the Macros panel); in Roleplay it's always on.

### Slash commands & quick macros
Type `/command` in the composer (or use the **⌘** picker):

- `/roll 1d20+5 [dc 15]` — roll dice and post the result (Roleplay).
- `/sys <text>` — set the chat's system override.
- `/continue`, `/regen` — continue or regenerate the last reply.
- `/help` — list commands and macros.
- **Your own macros** — define `name → body` in the **Macros panel** (all modes); run with `/name`.
  The body is expanded through the template engine and sent as your message.

### `/btw` — side chat about the current chat
`/btw [question]` opens a **separate floating Q&A thread** about the chat you're in — ask about
characters, plot, motives, continuity, choices. The main chat's transcript is injected as reference
context, and the side chat keeps its own conversation: **the main chat's history and prompt cache are
never touched**. Multi-turn, runs on your active endpoint, and works in every mode.

---

## Encrypted cloud sync (post-quantum)

Optional **end-to-end-encrypted** sync of your whole library (chats, characters, lorebooks, personas,
knowledge, settings) across devices, via the built-in server:

- **Hybrid post-quantum encryption** — a random AES-256-GCM data key encrypts your records, wrapped
  under **both** an **Argon2id** passphrase key **and** **ML-KEM-1024** (Kyber), so a future
  quantum adversary breaking one layer still faces the other.
- **Mandatory passphrase you create** — never generated, never stored, never sent to the server.
  You re-enter it each session/device. Forget it and the cloud copy is unrecoverable (an admin can
  reset it).
- **Last-write-wins merge** with tombstones; per-key storage quota; admin clear/reset controls.
- Requires a secure context (HTTPS/localhost) for WebCrypto.

---

## Images

Generation is gated behind the built-in server's **ComfyUI** proxy (or a browser-direct **RunPod
API** option):

- Character **portraits**, **emotion sprites**, **scene illustrations**, chat **backgrounds**,
  **auto avatars**, and **per-reply scene images**.
- Two styles: **line art** (default) and **illustration** (color).
- The RunPod option is browser-direct — image prompts leave your device for RunPod; it's labeled
  as such in the UI.

Browser-direct text endpoints (BeaverNet/Custom) are text-only; images need the built-in server.

---

## Knowledge base

A per-mode library of **documents and directories**:

- **Full-context** docs live whole in the stable system block.
- **Semantic RAG** for the rest — chunks are embedded once (cached vectors) and retrieved per turn,
  with optional **rerank**. Retrieval excerpts ride the last user message so the append-only prompt
  prefix (and its cache) stays intact.
- Local upload only; a file browser for directory docs.

---

## Generation control

A deep sampler suite for the ReadyArt forks (standard fields for generic OpenAI servers):

- Temperature, top-p, top-k, min-p, typical-p, repetition penalty/frequency/presence, smoothing,
  mirostat, and more — with presets.
- **Reasoning effort** and a **reasoning budget** (cap thought tokens, then force the answer).
- **Token logprobs** with a per-token inspector.
- **Antislop `ban_regex`** to suppress patterns, and a **response prefix**.
- **Slop list (`ban_slop`)** — ban exact words/phrases (one per line, plus an opt-in curated
  common-slop preset). Word-boundary aware ("delve" still allows "delved"), enforced in the
  engine with no backtracking; cost stays flat even for large lists.
- **Seed** control per chat; **max tokens** and stop sequences.
- Pairs with the engine's **MTP speculative decoding** and tensor-parallel paths for speed.

---

## Ways to connect

The login card is tabbed:

| Mode | What it is |
|------|-----------|
| **Server** | Same-origin TabbyAPI key — the full feature set (tools, images, TTS, embeddings, sync). |
| **Encrypted sync** | Key + mandatory passphrase; E2EE cloud sync, same-origin or a remote tabby. |
| **BeaverNet** | Public LLM-only endpoint (`net.beaverai.org`), anonymous or a `bn-` key. Text chat. |
| **Custom API** | Browser-direct login to any OpenAI-compatible URL + key (optional model). |

**Fork detection:** when the endpoint is detected as the ReadyArt tabbyAPI fork (public `/web/info`
probe), fork-only sampling fields are kept; generic servers get the standard text fields.

---

## Privacy, portability & themes

- **Local-first.** All data lives in the browser (IndexedDB), namespaced per server URL + key. The
  hosting server never sees chat content or keys. No telemetry.
- **Portable.** Full JSON backup/restore (with id remapping), SillyTavern character-card and
  lorebook import/export.
- **Themes.** Multiple built-in palettes (dark/light/seasonal), applied live.
- **Installable PWA** with an offline shell (network-first service worker). HTTPS recommended; on
  plain HTTP the chat still works, just without the worker.

---

## What needs the built-in server

The standalone site is **disconnected from any backend by design**. Browser-direct modes give you
text chat plus Open-Terminal REST tools. These extras require a **same-origin TabbyAPI login** (the
built-in server):

- MCP tool bridge, image generation (ComfyUI), TTS, embeddings/rerank, and encrypted sync storage.

An HTTPS page can only call `https://` endpoints (mixed content). The tabbyAPI fork sends permissive
CORS (`Access-Control-Allow-Origin: *`); behind another reverse proxy, pass those headers through.

---

## Hosting it yourself

Paths must stay identical — the app references absolute `/web/static/…` URLs:

| File in this repo | Served at |
|-------------------|-----------|
| `chat.html` | `/chat` |
| `sw.js` | `/sw.js` (root scope) |
| `web/static/…` | `/web/static/…` |

### nginx (HTTPS recommended)

```nginx
# Chat page
location = /chat {
    alias /var/www/chat/chat.html;
    default_type text/html;
    add_header Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; media-src 'self' blob:; connect-src 'self' https://net.beaverai.org https: http: ws: wss:; frame-ancestors 'none'; base-uri 'self'; form-action 'self'" always;
    add_header X-Content-Type-Options nosniff always;
    add_header X-Frame-Options DENY always;
    add_header Referrer-Policy no-referrer always;
    add_header Cache-Control no-store always;
}

# Static assets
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

No `/v1` proxy is needed — the site is disconnected from any backend by design. Only proxy `/v1` if
you later want the built-in server-side extras; those work same-origin only. The `ws: wss:` in
`connect-src` is for the Open-Terminal terminal WebSocket.

### Local preview

Any static server works if `/chat` maps to `chat.html`:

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

### Updating

The canonical source is `endpoints/web/static` in
[tabbyAPI-Fork](https://github.com/Ready-Art/tabbyAPI-Fork) (branch `ReadyArt`). To refresh this repo,
re-copy `chat.html`, `sw.js`, `chat.css`, `theme.js`, `register-sw.js`, `manifest.json`, `icons/`,
`chat/` — keeping the layout above. Releases bump the `?v=` cache-bust strings and the service-worker
`VERSION`; visitors pick up changes via the network-first worker or a hard refresh.

---

## Project layout

```
chat.html            # the single page (login + app shell)
sw.js                # PWA service worker (offline shell, network-first)
web/static/
  chat.css           # styles + themes
  theme.js           # theme bootstrap
  register-sw.js     # service-worker registration
  manifest.json      # PWA manifest
  icons/             # app icons
  chat/
    app.js           # UI application (modes, panels, generation, replies)
    api.js           # same-origin + browser-direct API clients
    store.js         # IndexedDB layer, backup/restore, chat records
    assistant.js     # assistant/agent logic, MCP tool defs, fork builder
    openterminal.js  # Open-Terminal REST + WebSocket terminal client
    terminal.js      # terminal helpers (key map, ANSI utilities)
    browser.js       # Open-Terminal browser viewer parsing
    subagents.js     # Agentic subagents
    chargen.js       # generators (character/persona/book/scenario/CYOA/gacha)
    isekai.js        # Isekai text-adventure system (worlds, powers, chaos fate)
    gamer.js         # Gamer System (levels, XP, skills, stat points, System voice)
    reputation.js    # reputation tracker (fame, infamy, faction standing, tiers)
    prompt.js        # system-prompt assembly
    knowledge.js     # knowledge base / semantic RAG
    sync.js          # E2EE sync engine
    crypto.js        # PQ hybrid crypto (Argon2id + ML-KEM-1024 + AES-GCM)
    vendor/          # vendored noble crypto + xterm.js (MIT)
    …                # cast, persona, presets, dice, media, tags, transcript,
                     # markdown, highlight, etc.
```

---

## Relationship to the forks

This frontend is the browser half of the ReadyArt project:

- **[Ready-Art/exllamav2-Fork](https://github.com/Ready-Art/exllamav2-Fork)** — the inference engine,
  adding tensor-parallel and **MTP speculative-decoding** paths on top of
  [ExLlamaV2](https://github.com/turboderp/exllamav2) (upstream by **turboderp**). Built and tested on
  **SM86 (Ampere, RTX 3090)**.
- **[Ready-Art/tabbyAPI-Fork](https://github.com/Ready-Art/tabbyAPI-Fork)** — the API server + this
  chat's built-in home, on top of [TabbyAPI](https://github.com/theroyallab/tabbyAPI) (upstream by
  **theroyallab**).

The forks are tested on 4× RTX 3090 (sm86); reported performance is a power-limited lower bound, not
the hardware ceiling. Issues and PRs welcome on the respective repos against the `ReadyArt` branch.

---

## License

AGPL-3.0 — see [LICENSE](LICENSE). Vendored libraries in `web/static/chat/vendor/` retain their own
licenses (MIT — noble crypto, xterm.js and its fit addon).
