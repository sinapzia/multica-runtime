# Runbook

Everything below assumes a Docker **Swarm** with exactly one manager, and that
the runtime is pinned to that manager (`placement: node.role == manager` in the
stack file). Named volumes are node-local, so the pin is what keeps state.

## This environment

The facts every procedure below depends on. Check them first; if one is no
longer true, fix it here before doing anything else.

| What | Value |
|---|---|
| Manager | `manager-sinapzia-01` (the only manager) |
| Build directory on the manager | **`/root/opt/multica-runtime`** — holds only `Dockerfile` and `entrypoint.sh` |
| How files reach the manager | **SFTP**, binary mode. The manager has no GitHub access: no `git clone`/`git pull` there, it is not a git repo |
| Source of the files | this repo, `main` — never edit them on the manager |
| Stacks (Portainer, web editor) | `multica-v2` → service `multica-v2_runtime`, daemon ID `vps-runtime-v2` **(the one to update)**<br>`multica` → service `multica_runtime`, daemon ID `vps-runtime` (old, still in use — do not touch) |
| `multica-v2` YAML | **`stacks/multica-v2.yml`** — exactly what is pasted in Portainer's web editor. Base + claude + opencode overlays hand-merged, without `gh_token`; update it whenever the base or an overlay changes |
| Image | built locally on the manager, tag set via the stack variable `MULTICA_RUNTIME_IMAGE` |

WARNINGs that show up on every boot and are **not** a sign the update broke
something:

- `no gh_token secret mounted` — the Portainer YAML of both stacks predates
  the `gh_token` secret. Only `gh pr create` is affected.
- `git SSH auth to github.com did not confirm` — present before and after
  every image change so far. Likely a false positive of the check itself
  (`ssh -T git@github.com` always exits 1, and the entrypoint runs with
  `pipefail`). If agents push fine, ignore it.

Anything else marked WARNING or ERROR in the boot logs is new and worth
stopping for.

Each stack picks its image only through its own `MULTICA_RUNTIME_IMAGE`.
Building a new tag changes nothing until you set it on a stack — so updating
`multica-v2` never touches `multica`.

## Stack files: base + provider overlays

The image ships **both** Claude Code and OpenCode (see `Dockerfile`) — which
provider(s) get *authenticated* on a given stack is controlled entirely by
which compose files you pass to `docker stack deploy -c`, not by rebuilding a
different image:

- `multica-runtime-stack.yml` — the base. Everything common to every
  deployment: the daemon, `multica_token`/`git_ssh_key`, the
  `multica_state`/`multica_workspaces` volumes, network, placement, resources.
  Never deployed alone in practice — it authenticates neither provider.
- `overlays/claude.yml` — adds the `claude_oauth_token` secret and
  `claude_state` volume.
- `overlays/opencode.yml` — adds the `openai_api_key` secret and
  `opencode_state` volume.
- `overlays/codex.yml` — **scaffolding, not functional yet**. The image has no
  Codex CLI and `entrypoint.sh` does not read `codex_api_key`. Kept in the
  repo so the pattern is ready once Codex support lands; see the comments in
  that file for what "landing" requires.

`docker stack deploy` merges multiple `-c` files the same way `docker compose`
does: top-level `secrets:`/`volumes:` maps merge by key, and the service's
`secrets:`/`volumes:` lists concatenate. So each combination below is just the
base plus whichever overlay(s) a given client needs — no duplicated stack
files to keep in sync:

| Client wants | Deploy with |
|---|---|
| Claude only | `-c multica-runtime-stack.yml -c overlays/claude.yml` |
| OpenCode only | `-c multica-runtime-stack.yml -c overlays/opencode.yml` |
| Both | `-c multica-runtime-stack.yml -c overlays/claude.yml -c overlays/opencode.yml` |

Only create the secrets the overlay(s) you're deploying actually reference —
see step 1 below.

---

## Installing on a fresh host

Follow these in order. Steps 0 and 1 are the ones people skip and then spend an
afternoon debugging.

### 0. Prerequisite: the Portainer Agent must be in cluster mode

**Only relevant if you deploy through Portainer.** Skip to step 1 if you deploy
by CLI.

This is the only stack in the environment that asks Docker to **create an
overlay network**. Every other stack attaches to a pre-existing
`external: true` network, which any node can do. Creating a network requires a
**manager**.

Portainer round-robins requests across its agents (`-H tcp://tasks.agent:9001`
is DNS-RR). If the agents have not formed a cluster, whichever agent answers
executes the request locally instead of forwarding it to a manager — so roughly
half of all deploys land on a worker and fail with:

    failed to create network <stack>_multica_runtime: Error response from daemon:
    This node is not a swarm manager.

The fix is one environment variable on the **agent** service of the Portainer
stack (see `stacks/portainer.yaml` in the `tuialat` repo):

```yaml
  agent:
    image: portainer/agent:sts
    environment:
      AGENT_CLUSTER_ADDR: tasks.agent
    deploy:
      mode: global
```

Redeploy the Portainer stack **by CLI, not from the Portainer UI** — you are
restarting Portainer itself, and from inside the UI the operation cuts off
halfway:

```bash
docker stack deploy -c stacks/portainer.yaml portainer
```

Verify the agents actually clustered — you want `serf: EventMemberJoin` lines
naming **both** nodes, and `Running in cluster mode`:

```bash
docker service logs portainer_agent --tail 80
docker service inspect portainer_agent \
  --format '{{json .Spec.TaskTemplate.ContainerSpec.Env}}'   # AGENT_CLUSTER_ADDR=tasks.agent
```

Also check **Settings → Environments → <environment> → URL** in Portainer. It
must be `tasks.agent:9001` (DNS round-robin over the agent tasks). A single node
IP, a node hostname, or a VIP-resolving name pins Portainer to one agent
forever — and it may not be the manager's.

**The cluster can also drop later, with the env var still set.** The deploy
then fails with:

    failed to get docker info: Error response from daemon: The agent was unable
    to contact any other agent located on a manager node

and the agent logs show `unable to redirect request to a manager node: no
manager node found`. Confirm `AGENT_CLUSTER_ADDR` is still there (inspect
command above), then restart the agents. That alone fixed it on 2026-12-09:

```bash
docker service update --force portainer_agent
docker service logs portainer_agent --since 2m | grep -iE "EventMemberJoin|cluster mode"
```

Each agent must log `EventMemberJoin` for both nodes before you retry the deploy.

### 1. Create the Docker secrets

Every stack declares its secrets as `external: true`, so **they must exist
before the first deploy** or it fails immediately. Create them once on the
manager; they are cluster-wide and shared by every stack that references them.

**Always required** (declared in the base file):

```bash
# Multica personal access token — Settings > API Tokens in the Multica UI.
printf '%s' '<multica-token>' | docker secret create multica_token -

# Git deploy/user key. Must have WRITE access — agents push branches.
# Must NOT have a passphrase; entrypoint.sh will tell you at boot if it does.
docker secret create git_ssh_key /path/to/id_ed25519

# GitHub API token so agents can `gh pr create` instead of just pushing a
# branch. A fine-grained PAT scoped to the repos agents touch, with
# "Pull requests: write" and "Contents: read" — do not hand it a
# classic/all-repo token. gh reads GH_TOKEN straight from the environment,
# no interactive `gh auth login` step.
printf '%s' '<gh-token>' | docker secret create gh_token -
```

**Only if deploying `overlays/claude.yml`:**

```bash
# Minted with `claude setup-token` on a machine that HAS a browser
# (requires a Pro/Max/Team/Enterprise plan). This is what removes the
# interactive `docker exec` login step entirely.
printf '%s' '<claude-oauth-token>' | docker secret create claude_oauth_token -
```

**Only if deploying `overlays/opencode.yml`:**

```bash
# OpenCode's built-in "openai" provider reads this from the environment.
printf '%s' '<openai-api-key>' | docker secret create openai_api_key -
```

`printf '%s'` (no `\n`) matters: a trailing newline inside a token secret is a
silent auth failure later. The SSH key is the exception — it needs its newlines,
which is why it is created from a file, and `entrypoint.sh` normalises CRLF and
the trailing newline on the way in.

Confirm: `docker secret ls` should list `multica_token`, `git_ssh_key` and
`gh_token`, plus `claude_oauth_token` and/or `openai_api_key` depending on
which overlay(s) this stack deploys with.

### 2. Get the build context onto the manager

The image is built **on the manager**, from this repo's `Dockerfile` and
`entrypoint.sh`. Those two files are the entire build context — nothing else in
the repo is used.

If the manager has GitHub access:

```bash
git clone git@github.com:sinapzia/multica-runtime.git /root/opt/multica-runtime
cd /root/opt/multica-runtime
```

If it does not (Portainer clones inside its own container, not onto the host —
so the manager typically has no GitHub credentials; **this is the case on
`manager-sinapzia-01`**), upload the two files by SFTP into
`/root/opt/multica-runtime/`. SFTP clients open in `/root`, so that is the
`opt/multica-runtime` folder you see on login — not the system `/opt`.

Two things to get right here:

- **Copy into a clean, dedicated directory** — `/root/opt/multica-runtime`,
  never `/root` itself or your home. `docker build .` tars the *entire* directory and uploads
  it to the daemon as the build context; pointing it at a home directory ships
  everything in it, including `.ssh` and `.bash_history`.

  Scope of the damage if you already did this: this Dockerfile has exactly one
  `COPY`, and it names `entrypoint.sh` explicitly. There is no `COPY . .`, so
  **nothing else can reach an image layer** — the resulting image is identical
  either way. What you get is a slow build, a build cache holding a snapshot of
  the directory, and a trap waiting for the day someone adds a broad `COPY`.
  Move the files and `docker builder prune`; there is no need to rebuild or
  rotate anything. Verify rather than trust:

  ```bash
  docker history --no-trunc multica-runtime:<tag> | grep -i copy
  docker run --rm --entrypoint sh multica-runtime:<tag> -c 'ls -a /root /home/node'
  ```

  A `.dockerignore` would blunt this, but it is not a substitute for a clean
  directory — it only filters what the daemon receives, and only what you
  remembered to list.
- **Use binary mode**, not auto/ASCII. An SFTP client in auto mode rewrites
  `entrypoint.sh` to CRLF and the container then dies at boot with a
  `bad interpreter` error that looks like nothing you changed.

### 3. Build the image on the manager

```bash
cd /root/opt/multica-runtime
docker build -t multica-runtime:<tag> .
```

Verify before deploying — the image starts under tini + `entrypoint.sh`, so
`--entrypoint` is required or you get a daemon instead of a version string:

```bash
docker run --rm --entrypoint opencode multica-runtime:<tag> --version
docker run --rm --entrypoint claude   multica-runtime:<tag> --version
```

Each must print exactly the `OPENCODE_VERSION` / `CLAUDE_CODE_VERSION` pinned
in the Dockerfile.

**Why on the manager, and why by CLI:**

- Swarm does **not** share an image store between nodes. The image has to exist
  on the node that will run the task, and `placement: node.role == manager`
  guarantees that node is the manager. No registry needed.
- Portainer's *Images → Build a new image* builds on **whichever node answers
  the request** — the same round-robin as step 0. You can end up with the image
  on the worker and the service on the manager, which then cannot find it.
  Building by CLI on the manager is deterministic.
- A registry would also solve this, and is the right answer if you ever run more
  than one manager. For an image rebuilt every few months it is not worth it.

### 4. Deploy the stack

**By CLI** (recommended — no routing involved at all). Pick the `-c` combo for
the provider(s) this client wants (see "Stack files: base + provider overlays"
above):

```bash
export MULTICA_RUNTIME_IMAGE=multica-runtime:<tag>
export MULTICA_WORKSPACE_ID=<workspace-uuid>       # see below if you don't have it yet

# Claude only
docker stack deploy -c multica-runtime-stack.yml -c overlays/claude.yml \
  --resolve-image never multica

# OpenCode only
docker stack deploy -c multica-runtime-stack.yml -c overlays/opencode.yml \
  --resolve-image never multica

# Both
docker stack deploy -c multica-runtime-stack.yml -c overlays/claude.yml \
  -c overlays/opencode.yml --resolve-image never multica
```

`docker stack deploy` does **not** read a `.env` file the way `docker compose`
does — the variables have to be exported in the shell.

`--resolve-image never` stops Docker from trying to look the tag up in a
registry to record its digest. Without it the deploy still succeeds, but prints
a `could not be accessed on a registry` warning that reads like a failure.

**Through Portainer** — Stacks → Add stack. **Both the web editor and a
git-backed stack work**, once step 0 is done; verified on this environment.
Pick whichever you prefer:

1. Name the stack **exactly** what you want the volume prefix to be — volumes
   are named `<stack>_<volume>`. Get it wrong and you come up with empty state.
2. Web editor: Portainer's editor only accepts one pasted file, it does not
   merge `-c` files like the CLI does — paste `multica-runtime-stack.yml`
   verbatim, then hand-merge in the `secrets`/`volumes` blocks from whichever
   `overlays/*.yml` this client needs (same keys, same indentation level;
   `services.runtime.secrets`/`services.runtime.volumes` are lists — just add
   the overlay's entries to them). Git-backed: newer Portainer versions accept
   multiple "Compose path" entries and will merge them the same way the CLI
   does — check your version supports it before relying on it; if not, fall
   back to the hand-merge above (or point it at a pre-merged file you maintain
   per client).
3. Stack environment variables: `MULTICA_RUNTIME_IMAGE` = your tag,
   `MULTICA_WORKSPACE_ID` = the workspace UUID.
4. Leave **"re-pull image" OFF** while the tag exists only in the manager's
   local image store. That toggle runs `docker pull`, which has nothing to pull
   from; Portainer has no equivalent of `--resolve-image never`. Turn it on only
   once you are pushing the image to a registry.
5. Deploy.

The one thing that is not reversible: Portainer cannot convert a git stack to a
web-editor stack in place. Switching later means deleting and recreating the
stack — which, because volumes are named `<stack>_<volume>`, is only safe if you
reuse the exact same stack name.

Historical note: deploys used to fail through the agent for both methods. That
was step 0 (`AGENT_CLUSTER_ADDR`), not the deploy method — it was originally
misdiagnosed as the git path being special, and it is not.

**First deploy, if you don't have the workspace UUID yet:** leave
`MULTICA_WORKSPACE_ID` unset, let it come up, then read the resolved UUID from
inside the container and redeploy with it pinned:

```bash
docker exec -it <container-id> multica workspace list --full-id
```

### 5. Verify

```bash
docker service ps multica_runtime --no-trunc      # Running, no restart loop
docker service logs multica_runtime --tail 80     # [entrypoint] lines, no WARNING
docker exec -it <container-id> ls /run/secrets/   # secrets match the overlay(s) you deployed
multica runtime list --output json
```

The `ls /run/secrets/` output should match what you deployed: `multica_token`,
`git_ssh_key` and `gh_token` always, plus `claude_oauth_token` and/or
`openai_api_key` depending on which overlay(s) you used.

`runtime list` should show **two** entries for this one container regardless
of which overlay(s) you deployed — the daemon registers one runtime per agent
CLI **installed in the image**, and the image always ships both:

```
<uuid>  Claude (<daemon-id>)    claude    online
<uuid>  Opencode (<daemon-id>)  opencode  online
```

If you deployed with only one overlay (e.g. `overlays/claude.yml` alone), the
other runtime still shows up **online** but has no auth secret — agents bound
to it will fail on their first call, and `docker service logs` will have the
matching entrypoint `WARNING`. That's expected: the overlay controls
*authentication*, not which runtimes get registered. Only bind agents to the
runtime(s) your overlay(s) actually authenticated.

If only the Claude one appears, the image you deployed predates OpenCode —
you deployed an old tag, or the build didn't actually run. Check
`docker exec -it <container-id> opencode --version`.

### 6. Bind agents

Nothing is bound to a new runtime automatically. Point an agent at one:

```bash
multica agent create --name "OpenCode Test" \
  --runtime-id <opencode-runtime-id> --model openai/<model>

multica agent update <agent-id> --runtime-id <runtime-id>
```

---

## Rebuilding the image

The agent CLIs live **inside the image**, not in the stack file — the stack only
says which image to run. Any change to `Dockerfile` or `entrypoint.sh`, and any
Claude Code / OpenCode version bump, needs a rebuild or the redeploy just brings
up the same binaries.

The stack YAML does **not** change for a rebuild — only the
`MULTICA_RUNTIME_IMAGE` stack variable does. Do every step in order; each one
has a check, and a step whose check fails stops the procedure. Paths and names
below are this environment's (see "This environment"); `<service>` is
`multica-v2_runtime` unless you are deliberately updating the old stack.

**1. Make the change in the repo.** The repo is the source of truth; the
manager only ever receives copies of it. Never edit the files on the manager.
(Committing/pushing can wait until step 6 confirms it works.)

**2. Write down the tag currently running** — it is your rollback. On the
manager:

```bash
docker service ls | grep runtime
```

✅ Check: you know the current tag of `<service>`.

**3. Upload the build context by SFTP.** From your local checkout, upload
`Dockerfile` and `entrypoint.sh` into `/root/opt/multica-runtime/` on the
manager, binary mode, overwriting what is there. Then on the manager:

```bash
ls -la /root/opt/multica-runtime/
grep -E '^ARG (CLAUDE_CODE|OPENCODE)_VERSION' /root/opt/multica-runtime/Dockerfile
file /root/opt/multica-runtime/entrypoint.sh
```

✅ Check: only those two files; the versions are the ones in your local
Dockerfile; `file` does **not** say `CRLF`.

**4. Build with a tag that has never been used.** Name it after what changed
(e.g. `claude-2.1.285`). If a build went wrong and you rebuild, use a new tag
again (`claude-2.1.285-b`) — never reuse one, or you can't tell the images
apart.

```bash
cd /root/opt/multica-runtime
docker build -t multica-runtime:<new-tag> .
```

✅ Check — both must match step 3's `grep` exactly. If they don't, you built
from stale files: go back to step 3, do not deploy.

```bash
docker run --rm --entrypoint claude   multica-runtime:<new-tag> --version
docker run --rm --entrypoint opencode multica-runtime:<new-tag> --version
```

**5. Deploy the new tag.** Portainer: Stacks → the stack (`multica-v2`) →
*Environment variables* → set `MULTICA_RUNTIME_IMAGE` to
`multica-runtime:<new-tag>` → leave the YAML untouched, "re-pull image"
**OFF** → *Update the stack*.

**6. Verify** — on the manager:

```bash
docker service ps <service>                 # new task Running, old one Shutdown
docker service logs <service> --tail 80     # [entrypoint] lines, daemon started
docker exec -it $(docker ps -qf name=<service>) claude --version
```

✅ Check: Running with no restart loop, and `claude --version` is the new one.
Only now commit and push the repo change.

**Rollback:** set `MULTICA_RUNTIME_IMAGE` back to the tag from step 2 and
update the stack again.

**Use a new tag every time.** Reusing one makes rollback impossible and the old
image is what the running container still needs — do not prune an image a
service is using, or it will not come back up after a restart.

---

## Blue/green: a second runtime alongside the current one

Useful for testing an image without touching a working runtime. The daemon
identity is parameterised, so this needs **no YAML edit** — only stack
environment variables:

| Variable | Default | Set it to |
|---|---|---|
| `MULTICA_DAEMON_ID` | `vps-runtime` | `vps-runtime-v2` |
| `MULTICA_AGENT_RUNTIME_NAME` | `VPS Runtime` | `VPS Runtime v2` |
| `MULTICA_RUNTIME_IMAGE` | `multica-runtime:latest` | the new tag |
| `MULTICA_WORKSPACE_ID` | *(unset)* | the workspace UUID |

**`MULTICA_DAEMON_ID` is not optional here.** Two daemons sharing an ID register
as the *same* runtime: both heartbeat the same row and both poll the same queue,
so a task meant for the old runtime can be claimed by the new one. That is a
race, not parallelism, and it breaks exactly the thing you were trying to keep
intact.

Deploy it under a different stack name (`multica-v2`), with the **same**
overlay combo (`-c` flags) as the stack you're shadowing — mismatching them
just gives the v2 runtime different providers than the one it's meant to
mirror. What is and isn't shared:

- **Secrets** — shared. They are `external`, cluster-wide.
- **Volumes** — new and empty (`multica-v2_multica_state`, …). That is fine:
  `entrypoint.sh` re-runs `multica login --token` and re-seeds `.claude.json`
  from the secrets on every boot, so a fresh stack comes up **already
  authenticated** with no interactive step. The one real cost is
  `multica_workspaces` starting empty — repo clones and task workdirs are gone,
  so the first task per repo is slower while it re-clones.
- **Network** — separate (`multica-v2_multica_runtime`). The old stack's network
  is untouched.
- **CPU/RAM** — *not* shared. Both containers land on the manager, 2 CPU / 4 GB
  each, next to the swarm control plane. Do not leave it that way indefinitely.

The stack name and daemon ID are effectively permanent — renaming means
redoing the whole migration. Runtime display names, however, are cosmetic and
changeable at any time:

```bash
multica runtime rename <runtime-id> --name "VPS Runtime (Claude)"
```

---

## Decommissioning a stack

In this order:

```bash
# 1. Move every agent off the old runtime FIRST.
multica agent update <agent-id> --runtime-id <new-runtime-id>

# 2. Remove the stack. Volumes survive this — keep them a few days as rollback.
docker stack rm <old-stack>

# 3. Only now remove any network the old stack owned.
docker network rm <old-stack>_multica_runtime

# 4. Delete the runtime records.
multica runtime delete <old-runtime-id>

# 5. Days later, once you're sure. Include only the provider volumes this
#    stack actually had (claude_state / opencode_state — whichever overlay(s)
#    it was deployed with):
docker volume rm <old-stack>_multica_state <old-stack>_multica_workspaces \
                 <old-stack>_claude_state <old-stack>_opencode_state
```

`multica runtime delete` **refuses** while agents are still bound to it. That
refusal is the safety net — do not defeat it with `--cascade`, which unbinds the
agents *and cancels their queued tasks*.

If the old stack was git-based in Portainer, delete its entry in the Portainer UI
too, or it lingers as an orphan.

---

## Capacity

`MULTICA_DAEMON_MAX_CONCURRENT_TASKS` is set to `1`. The default is 20, and this
container runs on the manager — a runaway agent here doesn't just cost you the
runtime, it costs you the node that governs the cluster.

One slot means every agent queues behind every other, including both providers:
Claude and OpenCode share the same container and therefore the same pool. Raise
it to 2–3 if queueing becomes the bottleneck; split into a second stack only if
you genuinely need the two providers running concurrently.

---

## GitHub CLI (`gh`) support

Auth is the `gh_token` secret: `entrypoint.sh` exports it as `GH_TOKEN`, which
`gh` picks up from the environment automatically — no `gh auth login` step,
and nothing to persist in a state volume. This is separate from
`git_ssh_key`: the SSH key can `clone`/`push`, but `gh pr create` and friends
go through the GitHub API, which needs its own token.

Use a **fine-grained** personal access token scoped to just the repos agents
touch, with `Pull requests: write` and `Contents: read` — not a classic token
with full-account access. If the secret isn't set, `git push` still works;
only `gh` calls fail, with a `WARNING` in `docker service logs` at boot as the
tell.

To rotate: `docker secret create gh_token_v2 ...`, update the stack to
reference the new secret name, redeploy, then remove the old one. Docker
secrets can't be updated in place.

---

## Claude Code login fallback

If the `claude_oauth_token` secret isn't set, log in interactively once
(credentials persist in the `claude_state` volume):

    docker exec -it <container-id> claude   # never with -u root

`-u root` writes the credentials to `/root/.claude`, outside the volume, and
they vanish on the next redeploy.

## Rotating the Claude Code OAuth token

Agents failing with `401 OAuth access token has been revoked` means the token
in the secret is dead. That happens if it expires or if someone signs out all
sessions on claude.ai, as happened on 2026-12-09. Restarting won't help: the
entrypoint reloads the same token on every boot.

1. Mint a new token on a machine with a browser: `claude setup-token`.
2. Create a new secret, named by date because secrets can't be updated in place:
   `printf '%s' '<token>' | docker secret create claude_oauth_token_YYYY_MM -`
3. Change `name:` under `secrets: claude_oauth_token:` in
   `stacks/multica-v2.yml` (and `overlays/claude.yml`). The key stays
   `claude_oauth_token`, so the mount path and `entrypoint.sh` don't change.
4. Paste the stack into Portainer and **Update the stack**. Check
   `docker service logs multica-v2_runtime` for
   `Claude Code will authenticate with the OAuth token secret.`
5. Remove the old secret with `docker secret rm <old-name>`.

## Bumping the pinned Claude Code / OpenCode version

`CLAUDE_CODE_VERSION` (2.1.285) and `OPENCODE_VERSION` (1.18.23) in the
Dockerfile are pinned on purpose — both self-updaters are disabled, so the
version baked into the image is what runs until the next rebuild. To bump
either, change its `ARG` default in the Dockerfile and follow "Rebuilding the
image" from step 2.

Available versions: `npm view @anthropic-ai/claude-code dist-tags` (prefer
`stable` over `latest`) and `npm view opencode-ai dist-tags`.

**A new model not showing up in Multica is not fixed by bumping Claude Code.**
The model picker in the Multica UI is Multica's own list, not something the
CLI reports. Bumping only matters so the CLI can actually *run* the model once
Multica offers it. To see which version added a model, search the changelog
(https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) for its
name — e.g. Opus 5.5 landed in 2.1.280.

The multica CLI is intentionally left on latest: the daemon auto-updates itself
at runtime by default (`MULTICA_DAEMON_AUTO_UPDATE`, unset in the stack file),
so pinning it in the image would only affect the first boot.

## OpenCode (OpenAI) support

Auth is the `openai_api_key` secret: `entrypoint.sh` exports it as
`OPENAI_API_KEY`, which OpenCode's built-in "openai" provider picks up from the
environment automatically — no `/connect` or `auth.json` step needed. The
multica binary never touches `OPENAI_API_KEY` itself; it is read by the
`opencode` CLI from the environment, which is why exporting it in the entrypoint
is the right place.

If a future OpenCode release stops auto-detecting the env var, fall back to:

    # one-time interactive login (never with -u root)
    docker exec -it <container-id> opencode auth login

or seed `~/.local/share/opencode/auth.json` by hand:

    { "openai": { "type": "api", "key": "<key>" } }

Either way, credentials persist in the `opencode_state` volume.

## Recovery

State lives in node-local named volumes on the manager node: `multica_state`
and `multica_workspaces` always, plus `claude_state` and/or `opencode_state`
depending on which overlay(s) this stack was deployed with. If that node is
lost, the volumes are lost with it — but because both `multica login` and the
Claude Code OAuth token are re-applied from secrets on every boot, redeploying
elsewhere does **not** require re-running any login step. What you actually lose
is the repo clone cache and task workdirs, which rebuild themselves.

The one thing that does not rebuild itself is the secrets. Keep them somewhere
you can get them back from.
