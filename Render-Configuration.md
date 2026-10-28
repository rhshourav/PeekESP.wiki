<html>
<body>
<!--StartFragment--><html><head></head><body><h1>PeekESP relay</h1>
<p><a href="https://render.com/deploy?repo=https://github.com/rhshourav/PeekESP">Deploy to Render</a></p>
<p>A small HTTPS service, built for <strong>Render's free tier</strong>, that lets the dashboard
work when <strong>nothing can accept an inbound connection</strong> — the host behind CGNAT,
on a network you don't administer, or anywhere a port forward isn't an option.</p>
<pre><code>host   ──POST /ingest/&lt;stream&gt;    (Bearer push token)──▶  relay  (one Render service)
ESP32  ──GET  /telemetry/&lt;stream&gt; (Bearer read token)──▶  relay
</code></pre>
<p>Both ends only ever dial <strong>out</strong> over HTTPS. One deployment serves any number of
independent <code>&lt;stream&gt;</code>s. There are <strong>no dependencies</strong> — no <code>npm install</code> step to
fail, nothing to compile.</p>
<h2>Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#deploy-on-render">Deploy on Render</a>
<ul>
<li><a href="https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#before-you-start">Before you start</a></li>
<li><a href="https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#option-a--blueprint-dashboard">Option A — Blueprint (dashboard)</a></li>
<li><a href="https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#option-b--command-line">Option B — Command line</a></li>
<li><a href="https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#after-the-first-deploy">After the first deploy</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#what-the-free-tier-means-for-this-design">What the free tier means for this design</a></li>
<li><a href="https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#three-modes">Three modes</a></li>
<li><a href="https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#endpoints">Endpoints</a></li>
<li><a href="https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#what-survives-a-restart">What survives a restart</a></li>
<li><a href="https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#limits">Limits</a></li>
<li><a href="https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#logs">Logs</a></li>
<li><a href="https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#pointing-the-firmware-and-agents-at-the-relay">Pointing the firmware and agents at the relay</a></li>
<li><a href="https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#test">Test</a></li>
<li><a href="https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#troubleshooting">Troubleshooting</a></li>
</ol>
<hr>
<h2>Deploy on Render</h2>
<p>There are two ways to get the same service running. Pick one.</p>

  | Option A — Blueprint | Option B — Command line
-- | -- | --
Where you work | Render dashboard + a git push | Terminal
Config source | render.yaml in your repo | Flags / a JSON body you send
Best for | Most people; repeatable; reviewable in git | Scripting, CI, no browser session
Auto-deploy gated on GitHub Actions | Yes, from render.yaml | One dashboard toggle (see B5)

</body></html><!--EndFragment-->
</body>
</html># PeekESP relay

[![[Deploy to Render](https://render.com/deploy?repo=https://github.com/rhshourav/PeekESP)](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/rhshourav/PeekESP)

A small HTTPS service, built for **Render's free tier**, that lets the dashboard
work when **nothing can accept an inbound connection** — the host behind CGNAT,
on a network you don't administer, or anywhere a port forward isn't an option.

```
host   ──POST /ingest/<stream>    (Bearer push token)──▶  relay  (one Render service)
ESP32  ──GET  /telemetry/<stream> (Bearer read token)──▶  relay
```

Both ends only ever dial **out** over HTTPS. One deployment serves any number of
independent `<stream>`s. There are **no dependencies** — no `npm install` step to
fail, nothing to compile.

## Contents

1. [[Deploy on Render](https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#deploy-on-render)](#deploy-on-render)
   - [[Before you start](https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#before-you-start)](#before-you-start)
   - [[Option A — Blueprint (dashboard)](https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#option-a--blueprint-dashboard)](#option-a--blueprint-dashboard)
   - [[Option B — Command line](https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#option-b--command-line)](#option-b--command-line)
   - [[After the first deploy](https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#after-the-first-deploy)](#after-the-first-deploy)
2. [[What the free tier means for this design](https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#what-the-free-tier-means-for-this-design)](#what-the-free-tier-means-for-this-design)
3. [[Three modes](https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#three-modes)](#three-modes)
4. [[Endpoints](https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#endpoints)](#endpoints)
5. [[What survives a restart](https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#what-survives-a-restart)](#what-survives-a-restart)
6. [[Limits](https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#limits)](#limits)
7. [[Logs](https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#logs)](#logs)
8. [[Pointing the firmware and agents at the relay](https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#pointing-the-firmware-and-agents-at-the-relay)](#pointing-the-firmware-and-agents-at-the-relay)
9. [[Test](https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#test)](#test)
10. [[Troubleshooting](https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#troubleshooting)](#troubleshooting)

---

## Deploy on Render

There are two ways to get the same service running. Pick one.

| | Option A — Blueprint | Option B — Command line |
|---|---|---|
| Where you work | Render dashboard + a `git push` | Terminal |
| Config source | `render.yaml` in your repo | Flags / a JSON body you send |
| Best for | Most people; repeatable; reviewable in git | Scripting, CI, no browser session |
| Auto-deploy gated on GitHub Actions | Yes, from `render.yaml` | One dashboard toggle (see B5) |

Both end at the same place: a free web service called `peek-relay` that answers
`GET /health`.

### Before you start

You need:

- This repository, `github.com/rhshourav/PeekESP`, on GitHub (the button above
  points at it — edit the link if you fork it). If you fork, enable **Actions** in
  your fork, because auto-deploy waits for them (see the free-tier section).
- A **Render account** (free). Sign up at <https://dashboard.render.com/> with
  GitHub, so Render can already see your repositories.
- **No other free web service** in the same Render workspace. See
  [[the free-tier section](https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#what-the-free-tier-means-for-this-design)](#what-the-free-tier-means-for-this-design): two free
  services exceed the monthly instance hours and Render suspends both.
- **Node 22** on your own machine, only if you want to run the tests or the
  `mint.mjs` tool locally. Render itself selects Node 22 through `NODE_VERSION`.

**What is already in the repo.** Nothing needs moving or renaming. Render requires
`render.yaml` at the **repository root**, and the relay lives in `relay/`:

```
PeekESP/                          ← repository root
├── render.yaml                   ← the Blueprint (free web service "peek-relay")
├── .github/workflows/relay.yml   ← runs the relay tests; gates auto-deploy
├── relay/                        ← the relay itself (Render's rootDir)
│   ├── package.json              ← `npm start` runs `node src/server.js`
│   ├── src/  test/  mint.mjs  live_pair.py
└── PeekESP/, android/, dietpi/, windows/, …   ← never redeploy the relay
```

What `render.yaml` sets, so you know what you are approving:

| Setting | Value |
|---|---|
| Service | `peek-relay`, type `web`, runtime `node`, plan `free` |
| Region | `singapore` (closest to Dhaka) |
| Root directory | `relay` |
| Build / start | `npm install` / `npm start` |
| Health check | `/health` |
| Auto-deploy | `checksPass` (waits for the GitHub Actions run) |
| Environment | `NODE_VERSION=22`; Render supplies `PORT` itself |

**Which branch to deploy.** The repo has two branches, `main` (the default) and
`Render`, and they contain the same relay and the same `render.yaml`. Either works.
Branch names on Render are **case-sensitive**: it is `Render` with a capital R, and
typing `render` will not match it. The *Deploy to Render* button always
uses the default branch (`main`); to deploy `Render`, use **New → Blueprint** and pick
the branch yourself. Whichever you choose, pushes to that branch are what trigger
later deploys.

Render reads the branch **on GitHub**, not the files on your disk, so anything you
change locally must be pushed first:

```bash
git push origin Render      # or: git push origin main
```

---

### Option A — Blueprint (dashboard)

A Blueprint is Render's infrastructure-as-code file. `render.yaml` describes the
service; Render reads it from GitHub and creates exactly what it says.

**A1. (Optional) Validate the file first.** This catches typos in 5 seconds
instead of after a failed sync. Needs the Render CLI — install steps are in
[[B1](https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#b1-install-the-render-cli)](#b1-install-the-render-cli).

```bash
cd PeekESP                        # the repository root, where render.yaml is
render login                      # once; opens your browser
render blueprints validate        # defaults to ./render.yaml
# or point at a file:   render blueprints validate path/to/render.yaml
```

Fix anything it reports, commit, push.

**A2. Create the Blueprint.** Either:

- **Click the *Deploy to Render* button** at the top of this file. Render opens the
  Blueprint creation page with your repo pre-filled. Or:
- In the dashboard: **New → Blueprint**.

**A3. Connect the repository.**

1. Under *Connect a repository*, choose your GitHub repo. If it is not listed,
   click **Configure account** (GitHub's app-install page), grant Render access to
   that repo, and come back.
   Alternatively paste a **public** repo's GitHub URL into the *Public Git
   repository* box.
2. Choose the **branch**: `Render` or `main` (see *Which branch to deploy* above —
   capital R, case-sensitive).
3. Give the Blueprint a name, e.g. `peek`. This is just a label for the group of
   resources; it is not the service name.
4. Click **Connect**.

**A4. Review and apply.** Render parses `render.yaml` and shows what it will create:
one **free web service** named `peek-relay` in the Singapore region. This
`render.yaml` has no `sync: false` variables, so Render will not ask you for any
values; optional secrets such as `PRECLAIMED` are added afterwards (see
[[After the first deploy](https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#after-the-first-deploy)](#after-the-first-deploy)). Check the summary, then click
**Deploy Blueprint** (labelled *Apply* on some screens).

If Render shows a validation error instead, the message names the line. Fix it,
push, and press **Retry**.

**A5. Watch the first deploy.** Open the new service and its **Logs** tab. A healthy
boot ends with a line like:

```
[relay] public URL https://peek-relay-x1y2.onrender.com  (firmware: RELAY_BASE_URL)
```

Copy that URL. The service is *named* `peek-relay`, but service names are global —
if it is taken, Render adds a suffix, so always read the real URL from the dashboard
or this log line. (The server's own default port is 8080; Render sets `PORT` to its
own value and the server reads it, so there is nothing to configure.)

The first deploy runs `npm install`, which finishes instantly because the relay has
no dependencies, then `npm start`. If the build fails, the log names the step.

**A6. Check it is alive.**

```bash
curl https://<your-url>/health
# {"ok":true,"configured":false,"streams":false,"durable":false,...}
```

`"durable":false` is **expected** on Render's free tier — see below. Everything works;
it is telling you that claims live in memory.

**A7. Changing things later.** Edit `render.yaml`, push, and Render re-syncs the
Blueprint. Because `render.yaml` sets `autoDeployTrigger: checksPass`, the deploy
waits for your GitHub Actions run to go green. To review what Render manages, open
**Blueprints** in the dashboard sidebar and pick your Blueprint.

---

### Option B — Command line

This route needs no browser after the first login. It uses the **Render CLI** for
authentication, validation, deploys and logs, and the **Render REST API** (plain
`curl`) to create the service.

> The CLI validates a Blueprint but, as Render documents it, does not apply one —
> applying a Blueprint is a dashboard action (Option A). Option B therefore creates
> the same service directly rather than through `render.yaml`. Keep the two in
> agreement by copying the values from your `render.yaml`.

#### B1. Install the Render CLI

```bash
# macOS / Linux (Homebrew)
brew install render

# Linux / macOS without Homebrew
curl -fsSL https://raw.githubusercontent.com/render-oss/cli/main/bin/install.sh | sh
```

Other methods (and Windows) are listed at <https://render.com/cli>. Confirm it works:

```bash
render --help
```

#### B2. Authenticate

**Interactive (your own machine):**

```bash
render login        # opens a browser; saves a CLI token locally
render workspaces   # list the workspaces your account can use
render workspace set   # choose the active workspace (CLI commands act on it)
```

CLI tokens expire periodically; if a command says you are signed out, run
`render login` again.

**Non-interactive (scripts, CI, servers):** create an API key at
<https://dashboard.render.com/u/settings#api-keys> and export it. An API key always
takes precedence over a CLI token and does not expire, so keep it secret.

```bash
export RENDER_API_KEY="rnd_xxxxxxxxxxxxxxxx"
```

#### B3. Validate `render.yaml`

Even if you create the service by hand, validating keeps the file you will rely on
later correct. Run it from the repository root:

```bash
cd PeekESP
render blueprints validate
```

#### B4. Create the service

**Find your workspace ID** (called `ownerId` by the API — it starts with `tea-` or
`usr-`):

```bash
curl -s https://api.render.com/v1/owners \
  -H "Authorization: Bearer $RENDER_API_KEY" | head -c 600
```

**Create the web service.** Only `ownerId` needs replacing; every other value below
is copied from this repo's `render.yaml`, so the two agree.

```bash
curl -s -X POST https://api.render.com/v1/services \
  -H "Authorization: Bearer $RENDER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "web_service",
    "name": "peek-relay",
    "ownerId": "<tea-or-usr-id-from-above>",
    "repo": "https://github.com/rhshourav/PeekESP",
    "branch": "Render",
    "rootDir": "relay",
    "autoDeploy": "yes",
    "envVars": [
      { "key": "NODE_VERSION", "value": "22" }
    ],
    "serviceDetails": {
      "runtime": "node",
      "plan": "free",
      "region": "singapore",
      "healthCheckPath": "/health",
      "envSpecificDetails": {
        "buildCommand": "npm install",
        "startCommand": "npm start"
      }
    }
  }'
```

Notes:

- `plan` **must** be `"free"`. `region` matches `render.yaml` (`singapore`); other
  choices are `oregon`, `ohio`, `virginia` and `frankfurt`. `branch` is `Render`
  with a capital R, or `main`.
- Forked the repo? Put your own URL in `repo`.
- The response is JSON. Note the service **`id`** (`srv-…`) and its **URL**
  (`serviceDetails.url`). Keep the ID; every later command uses it.
- A **private** repo must first be connected to your Render account in the dashboard
  (**Account Settings → GitHub**), otherwise Render cannot clone it. A **public**
  repo works as shown.
- If the name is taken, Render returns an error or a suffixed URL; always trust the
  URL in the response.
- You can also try the CLI's own creator — `render services create --help` shows its
  flags — but the API call above is the explicit, scriptable form.

Save the ID for the following steps:

```bash
export SRV=srv-xxxxxxxxxxxxxxxxxxxx
```

#### B5. Match the Blueprint's gated auto-deploy (recommended)

`autoDeploy: "yes"` deploys on every push. `render.yaml` instead waits for GitHub
Actions to pass, so a broken commit never replaces a working relay. To get the same
behaviour on a hand-created service, open the service in the dashboard →
**Settings → Build & Deploy → Auto-Deploy** and choose **After CI Checks Pass**.
(If you turn Actions off, leave it on *On Commit* or Render will wait forever.)

#### B6. Deploy and watch

Creating the service starts the first deploy. To trigger another, and block until it
finishes (exit code is non-zero on failure — handy in scripts):

```bash
render deploys create $SRV --wait --confirm
```

Useful flags: `--commit <sha>` deploys a specific commit, `--clear-cache` rebuilds
from scratch, `-o json` gives machine-readable output.

Read logs and status:

```bash
render services              # list services (interactive picker; add -o json for scripts)
render logs                  # pick a service and follow its logs
render help logs             # see every filter available
```

Look for the `[relay] public URL …` line.

#### B7. Verify

```bash
curl https://<your-url>/health
# {"ok":true,"configured":false,"streams":false,"durable":false,...}
```

#### B8. Set an environment variable from the terminal

Needed later for `PRECLAIMED` or `MASTER_SECRET`:

```bash
curl -s -X PUT "https://api.render.com/v1/services/$SRV/env-vars/PRECLAIMED" \
  -H "Authorization: Bearer $RENDER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"value": "<the JSON line from mint.mjs>"}'
```

Changing an environment variable restarts the service once. If a deploy does not
start on its own, run `render deploys create $SRV --wait --confirm`.

---

### After the first deploy

**Pin your stream (recommended; 1 minute).** Once your device shows its pairing code,
on **your own machine**:

```bash
cd relay
node mint.mjs --preclaim K7M2-P4QX-9R
```

Paste the JSON line it prints into Render as the `PRECLAIMED` environment variable —
dashboard: **service → Environment → Add**, or the command in [[B8](https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#b8-set-an-environment-variable-from-the-terminal)](#b8-set-an-environment-variable-from-the-terminal).
Saving restarts the service once. Why this is worth doing is the next section.

**Point the firmware at your URL** — see
[[Pointing the firmware and agents at the relay](https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#pointing-the-firmware-and-agents-at-the-relay)](#pointing-the-firmware-and-agents-at-the-relay).

---

## What the free tier means for this design

Read this once; it is the whole trade.

**It will not sleep while you use it.** Render spins a free service down after 15
minutes with no inbound traffic. A powered display polls every few seconds, so it
never gets there. If *everything* is off for 15 minutes the next request wakes it,
which takes on the order of a minute; the device shows `NO LINK` and recovers by
itself.

**It fits the monthly hours — if it's your only free service.** One always-on
service is about 744 hours against 750 free instance hours. A second free service
in the same workspace and Render suspends them all until the month turns.

**It restarts, and a restart forgets claims.** A free service has no disk, Render
may restart it at any time, and every deploy restarts it. Paired streams use
*trust on first use* — the first token to claim a stream owns it — and that record
lives in memory. After a restart your stream is unclaimed for the few seconds until
your device and PC next poll, and in that window someone who **already knew your
16-hex stream id** could claim it first.

**`PRECLAIMED` closes that window.** Environment variables survive a restart when
memory does not, so the relay re-applies your claim from the environment at every
boot. Tested: a stranger is refused on the very first request, including right
after a restart, and the idle sweep never forgets a pinned stream. What the
variable contains is the stream id and a SHA-256 of each token — not the pairing
code and not a working token. Treat it as something to keep private rather than
publish: the code carries only about 50 bits, so a hash is not a secret you can
hand out. Anyone who can read your service's environment can read it.

You only need `PRECLAIMED` for streams you want protected; anything else behaves as
before. Re-pairing gives a new code, so run `--preclaim` again and replace the value.

**Deploys are gated.** `render.yaml` sets `autoDeployTrigger: checksPass`, so
Render waits for the GitHub Actions run to go green and a broken commit never
replaces a working relay. Because it also sets `rootDir`, commits outside `relay/`
(your firmware) never redeploy it, and a `buildFilter` ignores tests, docs and the
mint tool inside `relay/`. Each of those matters because **every deploy restarts
the process**. If you turn Actions off, change the trigger to `commit` or Render
will wait forever.

**Keep-alive is set for Render's proxy.** It reuses connections for up to 120 s and
Node's default of 5 s makes it occasionally pick one Node has just closed — a 502
from a healthy service. The server holds connections open for 125 s, and a test
guards the value.

**What I couldn't confirm:** Render has suspended free services for traffic it
judged unusual and the limits aren't fully documented. This relay's traffic is
small, but I can't promise it won't be flagged. And **which CA signs
`*.onrender.com`** — `ca_certs.h` pins Google's GTS Root **R4** and ISRG Root X1
only, so check before flashing (the `openssl` command is in
[[Pointing the firmware and agents at the relay](https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#pointing-the-firmware-and-agents-at-the-relay)](#pointing-the-firmware-and-agents-at-the-relay)).

## Three modes

### Paired (the default, and no secrets at all)

The device shows a one-time code. You type it into the PeekESP app. Both sides
derive the same stream and token pair from it locally:

```
stream = SHA-256("peek-stream:" + CODE)  first 16 hex
push   = SHA-256("peek-push:"   + CODE)  first 48 hex
read   = SHA-256("peek-read:"   + CODE)  first 48 hex
```

The code never reaches this relay. Authentication is **trust on first use**: the
first push token and the first read token a stream ever sees are recorded (as
hashes), and everything afterwards must match. The guarantee is precisely *"once a
role is claimed, only that token works"* — not *"only the right token was ever
possible"*. That is the squatting window described above; `PRECLAIMED` removes it
for the streams you list. Paired streams are always 16 hex characters, which keeps
them in a separate namespace from named streams like `alice`.

### Shared (named streams) — stateless, so restarts cost nothing

```bash
cd relay
MASTER_SECRET=... npm run mint -- alice --url https://<your-url>
```

Runs entirely **offline** — the deployment is never touched. Tokens are derived,
not stored:

```
push token = HMAC-SHA256(MASTER_SECRET, "<stream>:push")  truncated to 48 hex
read token = HMAC-SHA256(MASTER_SECRET, "<stream>:read")  truncated to 48 hex
```

Because nothing is remembered, a restart cannot reopen anything. This is the mode
to choose if you would rather not rely on `PRECLAIMED`; the cost is typing a URL and
token into the device portal instead of pairing from its screen. Set `MASTER_SECRET`
in the dashboard's Environment tab (or with [[B8](https://claude.ai/chat/9ed40a45-e346-424b-94cd-204dd77a1c49#b8-set-an-environment-variable-from-the-terminal)](#b8-set-an-environment-variable-from-the-terminal)).
**It is the crown jewel**: anyone holding it can mint tokens for any stream. Never put
it in GitHub, and run `mint.mjs` on your own machine, never on the host. To revoke one
tenant, move them to a new stream name; rotating `MASTER_SECRET` invalidates
everything.

### Private (just you)

`/ingest` and `/telemetry` with no stream work against `PUSH_TOKEN` and `READ_TOKEN`
environment variables. All three modes can be active at once.

## Endpoints

| Method | Path | Token | Purpose |
|---|---|---|---|
| `POST` | `/ingest/<16 hex>` | paired push | A paired PC publishes (claimed on first use) |
| `GET` | `/telemetry/<16 hex>` | paired read | A paired device reads |
| `POST` | `/command/<16 hex>` | paired push | Queue a command for the device |
| `POST` | `/ingest/<name>` | derived push | A named stream's host publishes |
| `GET` | `/telemetry/<name>` | derived read | A named stream's device reads |
| `POST` | `/ingest` | `PUSH_TOKEN` | Single-tenant publish |
| `GET` | `/telemetry` | `READ_TOKEN` | Single-tenant read |
| `GET` | `/health` | none | `configured`, `streams`, `durable` |

`/telemetry` returns the stored JSON plus **`age_s`**, seconds since the last push;
the firmware shows `STALE` above 30 s. Request bodies are limited to 32 KB.

## What survives a restart

| | Survives? |
|---|---|
| Claims on streams listed in `PRECLAIMED` | **Yes** — re-applied from the environment at every boot |
| Named-stream access | **Yes** — nothing is stored; it is recomputed |
| Claims on any other paired stream | No — reopened until the device and PC reconnect |
| The latest telemetry | No — the device sees `503 no telemetry yet` for up to one push interval, which is the honest answer rather than a stale snapshot dressed up as live |
| A queued command | No — commands expire after 5 minutes anyway |

(If you later move to a host with a disk, set `DATA_DIR` and claims for *every*
stream persist to `claims.json`; `/health` then reports `"durable":true`.)

## Limits

Defaults, all settable as environment variables:

| Variable | Default | What it bounds |
|---|---|---|
| `MAX_STREAMS` | 2000 | Paired streams. Anyone can create one just by presenting a bearer token, so this has to be capped. Past it *new* pairings get `503 not accepting new paired streams`; existing ones are unaffected. Measured: ~55 MB idle plus ~27 MB per 1,000 streams in the worst case (six machines each); the free instance has 512 MB, so there is room to raise it, though I only measured up to 1,000. |
| `IDLE_DAYS` | 90 | An unpinned paired stream untouched this long is forgotten. Every re-pair abandons one. |
| `UPDATE_CHECK` | on | `off` stops the relay asking GitHub for the newest release (the device's "update available" banner). |
| `LOG_REQUESTS` | off | `1` logs every request, not only failures. |

There is **no per-client rate limiting**. A determined abuser could fill the cap and
lock out *new* pairings (not existing ones). Fine for a relay shared with a few
people; for a public one, put it behind something that rate limits.

## Logs

Render's **Logs** tab (or `render logs`) shows failures only, not every poll. Paths
are logged as `/telemetry/4b90…` — **four characters of the stream id, never the
whole thing**, because the stream id is what resists squatting. Query strings,
including the discouraged `?token=` fallback, are never logged.

## Pointing the firmware and agents at the relay

The relay's URL has to reach four places. In this repository **all of them still
hold the previous relay's URL** (`https://peek-relay.peekesp.workers.dev`), so
nothing connects to your new relay until you change them.

| File | What to change |
|---|---|
| `PeekESP/PeekESP.ino` (line ~129) | the default in `#ifndef RELAY_BASE_URL` |
| `PeekESP/secrets.example.h` (line ~27) | the commented example; copy to `secrets.h` and set your own |
| `dietpi/peek-agent.py` (line ~75) | `RELAY_BASE`; or set `PEEK_RELAY_BASE` at run time |
| `windows/peek_config.py` (line ~44) | `DEFAULT_RELAY_BASE` |

**1. The firmware's `RELAY_BASE_URL`.** Set it once at build time — either
`#define RELAY_BASE_URL "https://<your-url>"` in `PeekESP/secrets.h`, or
`-D RELAY_BASE_URL=\"https://<your-url>\"` under `build_flags` in `platformio.ini`.
Editing the `#ifndef` default in `PeekESP.ino` also works.

A device that has **already stored a relay URL will not follow a new constant.** The
firmware writes `relay_base` into NVS on first boot (`PeekESP.ino`, `config_save()`),
and NVS survives reflashing, so changing the constant and reflashing does nothing;
the device keeps using the stored value, and there is no portal field to edit it. The
fix is two lines in `PeekESP/PeekESP.ino` (currently around lines 522 and 554):

```diff
 // config_load()
-  prefs.getString("rbase",  cfg.relay_base,  sizeof cfg.relay_base);
 // config_save()
-  prefs.putString("rbase",  cfg.relay_base);
+  prefs.remove("rbase");
```

The alternative, *erase all settings* on each device, also wipes its WiFi.

**2. Check the certificate chain before you flash anything.**

```bash
openssl s_client -connect <your-host>:443 -showcerts </dev/null 2>/dev/null \
  | grep -E "^ *[0-9]+ s:|^ +i:"
```

If the chain ends at **GTS Root R4** or **ISRG Root X1** (or something they signed),
nothing to do. If it ends at another root — GTS Root R1, say — add that root to
`ca_certs.h`, or use the portal's *Verify TLS certificate* switch to get a device
running meanwhile. The comment at the top of `PeekESP/ca_certs.h` describes the
previous relay's certificates; update it once you know which root signs yours.

**3. The Linux and Windows agents.** `RELAY_BASE` in `dietpi/peek-agent.py` and
`DEFAULT_RELAY_BASE` in `windows/peek_config.py` (see the table above).
`relay/live_pair.py` checks that the Linux agent's default matches the relay you
point it at, so run it after editing (see *Test*).

Paired streams need no migration when the URL changes: the same code derives the same
stream and tokens, and the new relay sees them as unclaimed until the device and PC
connect. You can run two relays side by side while devices are reflashed.

## Test

```bash
cd relay
npm test
```

**86 checks** in `test/worker.test.mjs` — routing, auth, isolation, multi-machine
slots, TTL, legacy upgrade, commands, and the cross-implementation vectors.

**70 checks** in `test/server.test.mjs` — a real HTTP server on a real socket: body
limits (including chunked), twenty simultaneous first-claims producing exactly one
winner, claims surviving a restart, a damaged or unwritable data directory, the cap
and the idle sweep, that no log line contains a token or a full stream id, that a
pinned stream refuses a stranger on its first request and after a restart, and that
the keep-alive outlasts Render's proxy. Where a claim is meant to leave a hole
open, there is a control test showing the hole.

Tested on Node 22, which `render.yaml` selects via `NODE_VERSION`. **Not exercised
here: an actual deploy to Render.** `render.yaml` was checked against Render's
documented field names, not by applying it. Run `render blueprints validate` to check
it yourself.

Against a live deployment:

```bash
python relay/live_pair.py https://<your-url>     # from the repository root
```

plays both the PC and the device from a fresh code. On a host that should have a
disk, `PEEK_REQUIRE_DURABLE=1` turns the persistence note into a failure.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Render can't find the branch | Branch names are case-sensitive. It is `Render` (capital R), not `render`. |
| Blueprint page shows a validation error | Run `render blueprints validate`; the message names the line. Fix, push, press **Retry**. |
| Repo isn't listed when creating the Blueprint | Render's GitHub app lacks access. Click **Configure account** and grant it the repo. |
| `render: not logged in` / `401` from the API | CLI token expired — run `render login` — or `RENDER_API_KEY` is missing or wrong. |
| API create returns an error about the repo | A private repo isn't connected to your Render account. Connect GitHub in **Account Settings**, or use a public repo. |
| Pushed to GitHub, nothing deployed | `checksPass` is waiting for Actions. Check the *Actions* tab is enabled and the run is green — or set `autoDeployTrigger: commit` (dashboard: *On Commit*). |
| Firmware commit didn't redeploy the relay | Working as designed: `rootDir` ignores commits outside `relay/`. |
| Build fails: directory `relay` not found | `rootDir` doesn't match your layout — the relay must be in `relay/` on the deployed branch. |
| Device `NO LINK` for ~a minute, then fine | The service had slept or just restarted. |
| `401` on a stream that used to work | After re-pairing, `PRECLAIMED` still holds the old code's claim. Run `--preclaim` with the new code and replace the value. |
| The URL isn't `peek-relay.onrender.com` | The name was taken. Use the URL from the dashboard, the boot log, or the API response. |
| Both services suspended mid-month | A second free service pushed the workspace past 750 instance hours. Remove one. |
| `/health` says `"durable":false` | Expected on Render free. |