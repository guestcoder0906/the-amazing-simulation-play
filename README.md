# The Amazing Digital Circus: play

The 3D world and character sandbox from [the-amazing-simulation](https://github.com/guestcoder0906/the-amazing-simulation), ready to play.

## Two ways to play

| Page | Claude | Limits |
|---|---|---|
| `index.html` (start page) | The game runs as a **Claude artifact**, on each player's **own Claude account** (signed in at claude.ai). No API key. | The player's own Claude plan |
| `game.html` | The **site's Claude**: the owner's `CLAUDE_API_KEY`, through `api/claude.ts` (the key never reaches the browser) | Shared by everyone who plays this way; may stop working |

The start page offers playing on your Claude account (opens the artifact on claude.ai; Claude asks signed-out players to log in).
In the game, when Claude is not available (signed out, or Claude not allowed), it asks the player to sign in to Claude.
If they decline (on the start page or in the game), it first warns that the game will use the site's Claude, with limits shared by everyone, and then opens `game.html`.
If the site's Claude does not work, `game.html` says so and offers signing in to Claude instead.

## Shared library (everyone sees saved assets)

Saved creations, characters, animations, actions, systems, scripts, songs and named worlds go to one shared library that every
player sees: on this website, in the local version (its server forwards to this website), and in the claude.ai artifact (a copy is
bundled each time it is published, and the artifact also shares saves among everyone who opens it). Each device keeps its own copy too,
so the library works offline and saves are sent when the connection is back.

One-time setup on Vercel (the library answers "not set up" until this is done):

1. Project -> Storage -> Create Database -> **Upstash for Redis** (free tier) -> connect it to this project. Vercel adds
   `KV_REST_API_URL` and `KV_REST_API_TOKEN` itself.
2. Project -> Settings -> Environment Variables: `LIBRARY_KEY` = a long secret of your choice (the owner key).
3. Optional: `LIBRARY_WRITES` = `everyone` to let every player add to the shared library. The default, `owner`, lets everyone *see*
   the shared library but only adds saves made on a device where the owner key was entered (library panel -> Owner key).
   Library items contain code that runs in every player's game, so only choose `everyone` if you trust every player.
4. Redeploy. To use the same library from another Vercel project, connect the same Redis database to it.

### The artifact, live

The claude.ai artifact cannot reach the internet, so it syncs with this library through a claude.ai connector this site provides.
Add it once: claude.ai -> Settings -> Connectors -> Add custom connector, name **Amazing Simulation Library** (exactly), URL
`https://theamazingdigialcircus.vercel.app/api/connector`, then allow it when the artifact asks. From then on the artifact syncs both
ways, live: new website saves come in, saves made in the artifact go to the website. It also copies website saves into the artifact's
own shared database, so everyone who opens the artifact sees them, even without the connector. Until the connector is added and
allowed, the artifact keeps working with its own shared library and the copy bundled at publish. It checks again every 30 seconds and
whenever you come back to the tab, and starts syncing as soon as it can.

The local version uses `SIM_LIBRARY_URL` (default `https://theamazingdigialcircus.vercel.app/api/library`).

## Set up

1. The artifact must be shared as **Anyone with the link** (its link is `ARTIFACT_URL` in `index.html`).
2. Deploy on Vercel: import this repository (framework Vite, no other settings). Add `CLAUDE_API_KEY` (and optionally
   `GEMINI_API_KEY`) under Project Settings -> Environment Variables, then redeploy.
3. If the Vercel address is not `https://the-amazing-simulation-play.vercel.app`, change `SITE_CLAUDE_URL` in the artifact
   (it links signed-out players to `game.html`).

Claude does not allow artifacts inside other websites (claude.ai only allows framing by itself), so "Play with Claude" opens
the game on claude.ai. Everything else runs on Vercel; `game.html` needs Vercel for `api/claude.ts`.
