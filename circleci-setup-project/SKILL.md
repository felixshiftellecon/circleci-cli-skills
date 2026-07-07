---
name: circleci-setup-project
description: Set up a CircleCI project from the terminal using the circleci CLI — create AND follow the project, add pipeline definitions, triggers, and env vars, then trigger a run and read job output to verify. Use whenever asked to connect a repo to CircleCI, set up or configure a CircleCI project, add a pipeline or trigger, or run/verify a pipeline via the CLI instead of the web app. Covers github/bitbucket OAuth orgs and circleci standalone orgs, distinguishes OAuth vs GitHub App pipelines, and flags which steps only work for GitHub App pipelines.
---

# Set up a CircleCI project via the CLI

Connect a repo to CircleCI and get a pipeline running — entirely from the terminal
with the `circleci` CLI + REST API. No web UI.

## Org type & pipeline type — read this first

Two *separate* things decide which commands apply. Don't try to infer either from
`vcs_type` alone — it doesn't reliably distinguish them.

### Org type — fixed, read from the org slug (`Organization Settings > Overview`)

| Org type | Slug | How it's created | VCS integrations available |
|---|---|---|---|
| `github` | `gh/<org>` (aka `github/<org>`) | Auto-imported on GitHub OAuth login | GitHub OAuth (built-in) **+** GitHub App (add-on) |
| `bitbucket` | `bb/<org>` | Auto-imported on Bitbucket OAuth login | Bitbucket Cloud OAuth (built-in) only |
| `circleci` | `circleci/<orgUUID>` | Created manually (web app / API / CLI) | GitHub App, GitLab (SaaS + self-managed), Bitbucket Data Center — all add-ons |

`gh/` and `bb/` are **OAuth orgs**; `circleci/<orgUUID>` is a **standalone org**.
"Standalone" refers to the GitHub App / GitLab / Bitbucket Data Center integrations.

### Pipeline type — what actually gates steps 3–4

- **OAuth pipeline** — the classic pipeline. Exactly one per project, auto-created when the
  project is set up; config *must* be `.circleci/config.yml` in the project's own repo;
  checkout = that repo. This is all a `bb/` project or an OAuth-only `gh/` project gets.
  There is **no** CLI pipeline-definition/trigger creation for it.
- **GitHub App pipeline** (a "standalone" pipeline) — zero/one/many per project, config in
  any repo & path, cross-repo triggers, external repo IDs. **This is what `pipeline create`
  (`--config-provider github_app`) and `project trigger create` build**, and it requires the
  **CircleCI GitHub App to be installed**.

**Key point: the GitHub App is an add-on that
installs *into* a `gh/` OAuth org.** So GitHub App pipelines coexist with the classic OAuth
pipeline in the *same* `gh/` project. A `gh/` slug does **not** mean "OAuth only" — it's an
OAuth org that may *also* run GitHub App pipelines.

**CLI coverage for steps 3–4:** only **GitHub App / GitHub App Server** pipelines are
buildable from the CLI (`--config-provider`/`--checkout-provider github_app`/`github_server`).
**GitLab and Bitbucket Data Center are standalone too but have no CLI provider** — create
their pipelines in the web app. Everything slug-addressable (env vars, contexts,
`pipeline run`, `config validate`, `project get`, `open`) works for every org — just swap the
`gh/`/`bb/`/`gl/`/`circleci/` prefix.

## 0. Preflight

```bash
circleci version
circleci api api/v2/me        # confirm the token works (auto-reads $CIRCLE_TOKEN)
```
- The CLI auto-reads `CIRCLE_TOKEN` from the env. If missing, set it or run
  `circleci setting set token <token>`.
- `circleci api <path>` is relative to **`/api/v3`** — prefix `api/v2/...`
  explicitly for v2 endpoints. Use `-d '<json>'` for a POST body, `-X DELETE` to delete.

## 1. Gather IDs

```bash
circleci api api/v2/me/collaborations          # org slug (gh/<org>) and org UUID (field: id)
gh api repos/<org>/<repo> --jq .id             # GitHub repo external id (needed for pipeline defs)
circleci project get --project gh/<org>/<repo> --json   # existing project UUID, or a not_found error
```

## 2. Create AND follow the project (the two-step the v2 API requires)

The v2 `project create` endpoint **creates the project entity but does not link it to the
repo, add a webhook, or add any follower.** CircleCI deliberately skips webhooks for
projects with no followers (to avoid spending credits), and the Pipelines dashboard only
shows projects you *follow*. So a created-but-unfollowed project shows **"needs to be set
up"** with an **empty Pipelines page** — even though direct pipeline links still work.
`project follow` (v1.1) is what creates the webhook and completes setup.

**OAuth orgs (`gh/<org>` and `bb/<org>`)** — always do both, in order:
```bash
circleci project create <repo-name> --org gh/<org> --json   # v2: makes the entity; NO webhook, NO follower
circleci project follow --project gh/<org>/<repo>            # v1.1: creates the webhook, marks it set up
# Bitbucket: identical with the bb/ prefix
```

**Standalone orgs (`circleci/<orgUUID>`)** — `create` the project, then connect a repo by
adding a pipeline definition (steps 3–4); `follow` to surface it on your dashboard:
```bash
circleci project create <name> --org circleci/<orgUUID> --json
```

Verify it's actually set up (`project list` returns only *followed* projects — this is the
check that catches the "needs setup / empty Pipelines page" trap):
```bash
circleci project list | grep <repo>     # must list the slug; if absent, it isn't set up yet
```
If a followed project still won't show its pipelines, refresh permissions
(`User Settings > Account Integrations > Refresh Permissions`) and confirm org deploy keys
aren't disabled.

## 3. Add a pipeline definition  — GitHub App / GitHub App Server pipelines only

> **OAuth pipelines, GitLab, Bitbucket:** skip steps 3–4 — there's no `pipeline create` for
> them. An **OAuth pipeline** just runs `.circleci/config.yml` from the project's own repo on
> push (it's auto-created when you set up/follow the project at step 2, and can't be edited).
> **GitLab / Bitbucket Data Center** standalone pipelines exist but must be created in the web
> app. Jump to steps 5–7 for env vars and verification.
>
> These steps require the **CircleCI GitHub App to be installed** on the org (works in a `gh/`
> OAuth org with the App added, or a `circleci/<orgUUID>` standalone org).

A pipeline definition sets **where the config comes from** (`config_source`) and
**what gets checked out** (`checkout_source`). For a standard single-repo project,
point both at the same repo. The config path can be any directory, not just `.circleci/`.

```bash
circleci pipeline create \
  --project-id <PROJECT_UUID> --name <name> \
  --config-provider github_app   --config-repo-id <REPO_EXT_ID>   --config-file .circleci/config.yml \
  --checkout-provider github_app --checkout-repo-id <REPO_EXT_ID> \
  --json
```
- `--config-provider`: `github_app`, `github_server`, or `circleci`.
  `--checkout-provider`: `github_app` or `github_server` only (no `circleci`).
  `--config-repo-id` / `--checkout-repo-id` are required for the `github_app`/`github_server` providers.
- **Central config** (config lives in a different repo): set `--config-repo-id` to the
  central repo and `--checkout-repo-id` to the app repo.

Inspect / list:
```bash
circleci pipeline list --project gh/<org>/<repo> --json
circleci api api/v2/projects/<PROJECT_UUID>/pipeline-definitions
```

## 4. Add a trigger (auto-run on VCS events)  — GitHub App / GitHub App Server pipelines only

```bash
circleci project trigger create \
  --project-id <PROJECT_UUID> --pipeline-definition-id <DEF_ID> \
  --provider github_app --repo-id <EVENT_SOURCE_REPO_EXT_ID> \
  --event-preset all-pushes \
  --json
```
- `--provider`: `github_app`, `github_server`, `github_oauth`, `webhook`, or `schedule`
  (defaults to `github_app`). `github_app`/`github_server`/`github_oauth` require `--repo-id`.
- Presets: `all-pushes`, `only-tags`, `default-branch-pushes`, `only-build-prs`,
  `only-open-prs`, `only-labeled-prs`, `only-merged-prs`, `only-ready-for-review-prs`,
  `only-branch-delete`, `only-build-pushes-to-non-draft-prs`, `only-merged-or-closed-prs`,
  `pr-comment-equals-run-ci`, `non-draft-pr-opened`, `pushes-to-merge-queues`.
- `--config-ref <branch>` — only when the config repo differs from the event source.
- `--checkout-ref` is **rejected** when the checkout repo == the event source
  (checkout follows the pushed ref).
- Multiple `all-pushes` triggers on one repo all fire on every push (cross-fire).

## 5. Environment variables & contexts (if the build needs secrets)

```bash
circleci envvar set  --project gh/<org>/<repo> MY_VAR                 # prompts for value (not echoed)
circleci envvar list --project gh/<org>/<repo>
circleci context create --org-id <ORG_UUID> <context-name>
```
Read secrets safely (never hardcode): pipe from `op read`/stdin rather than args on the command line.

## 6. Trigger a run and verify

```bash
circleci pipeline run --project gh/<org>/<repo> --definition-id <DEF_ID> --branch <branch> --json
#   --branch sets both config-fetch and checkout ref; --param key=value passes params (repeatable)

# drill down: pipeline -> workflow -> job -> step output
circleci api api/v2/pipeline/<PIPELINE_ID>/workflow      # workflow ids + status
circleci api api/v2/workflow/<WORKFLOW_ID>/job           # job ids + numbers + status
circleci job output list <JOB_UUID>                      # step logs — confirm expected behavior
```
Prefer `pipeline run` (definition-targeted) for verification: it bypasses triggers,
so it won't cross-fire other definitions.

## 7. Validate config locally first (optional, fast feedback)

```bash
circleci config validate <path>       # syntax + schema
circleci config process  <path>       # expand orbs/params to the final compiled config
```

## Checklist
- [ ] `circleci api api/v2/me` succeeds
- [ ] org type noted (OAuth `gh/`,`bb/` vs standalone `circleci/<orgUUID>`) and pipeline type (OAuth vs GitHub App)
- [ ] org UUID + (GitHub App pipelines only) repo external id gathered
- [ ] `project create` **+** `project follow` for OAuth orgs; standalone: `create` + connect repo via pipeline def
- [ ] `circleci project list` lists the project slug (proves it's followed/set up, not just created)
- [ ] **GitHub App pipelines only:** pipeline definition created (correct config/checkout repo + path)
- [ ] **GitHub App pipelines only:** trigger created (if auto-run wanted). OAuth pipelines auto-run from `.circleci/config.yml` in the repo
- [ ] env vars / contexts set (if needed)
- [ ] `pipeline run` succeeds; `job output list` shows expected output

## Gotchas
- v2 API needs the explicit `api/v2/` prefix on `circleci api`.
- URL orbs require an org allow-list entry first, or config processing fails:
  `circleci api api/v2/organization/<ORG_UUID>/url-orb-allow-list -d '{"name":"..","prefix":"https://raw.githubusercontent.com/<org>/<repo>/","auth":"none"}'`.
- **Create ≠ set up.** The v2 `project create` makes the entity but adds no follower and no
  webhook (CircleCI skips webhooks for follower-less projects to avoid credit spend), so the
  web app shows "needs to be set up" with an empty Pipelines page while direct pipeline links
  still work. `project follow` (v1.1) creates the webhook and completes setup; confirm with
  `circleci project list` (followed projects only). `circleci onboard` does follow
  automatically, but it's a single-repo interactive flow and does none of the pipeline-def/
  trigger/allow-list wiring — not a substitute for these steps.
- **Slug tells you the org type, not the pipeline type.** `gh/`/`bb/` = OAuth org,
  `circleci/<orgUUID>` = standalone org. It does NOT tell you whether a project runs OAuth or
  GitHub App pipelines — the GitHub App can be installed into a `gh/` org, so a `gh/` project
  may run GitHub App pipelines (pipeline defs/triggers) despite its OAuth-style slug. Standalone
  projects are addressed as `circleci/<orgUUID>/<projUUID>`. Use `--project-id` to avoid slug ambiguity.
- **The CLI stands a project up but can't tear it down.** There is no `project delete`,
  `unfollow`, or `archive`, and no delete for pipeline definitions or triggers — creation
  is not symmetric with removal. The only teardown the CLI offers is `context delete` and
  `project envvar delete`. **Delete a project in the web app** (Project Settings → Overview →
  Delete Project); scripted teardown of a project has no supported CLI/API path.
- Always confirm a real run + job output — a green "success" status alone doesn't
  prove the step did what you intended.
