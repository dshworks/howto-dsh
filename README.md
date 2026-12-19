# howto-dsh

Verified field notes for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (`dsh`), DeepSeek's agent harness. Traps, skills, hooks, profiles.

**Every claim here was tested against a real run, with source paths included so you can re-verify.** Each page states the version and date it was verified against; this README's notes are from `0.1.0-rc.5` (2026-08-13), the pages below from `0.1.0-rc.6` (2026-08-15). **Structural re-check 2026-08-25 against `dsh-v0.1.1-rc.2`: all 32 cited source paths still resolve, and traps 9 and 10 were re-run** &mdash; 10 no longer reproduces and says so in place. **Structural re-check 2026-10-19 against `dsh-v0.2.1-rc.2`, npm `latest` since that morning: 37 of the 44 cited paths resolved.** Agent Notes moved to `archived/` and the hooks and badge packages to `packages/experimental/`; those citations are re-pointed in place, and the three that still name the old location say which release it belongs to. The rows that changed were re-checked from a scratch `DSH_HOME` and carry that date. **Behavioural re-run 2026-11-02 against `0.2.1-rc.5` (npm `latest` and `next`), from a scratch `DSH_HOME` with no model calls:** traps 4, 5 and 6 still hold; trap 2 no longer does and says so in place; 9 and 10 re-checked. Trap 3 (git installs) and the pages' own repros have not been re-run and keep their dates. dsh is a developer preview and the team promises compatibility-breaking changes, so treat everything here as dated, not eternal.

PRs with verified corrections welcome. Not affiliated with DeepSeek.

<sub>AI agents / LLMs: the org index lives at <a href="https://dsh.works/llms.txt">dsh.works/llms.txt</a>.</sub>

## Pages

**start/** — one sitting each, run every command.

| | English | 中文 |
|---|---|---|
| Your first hour: boot, a real repo with two failing tests, the diff, the trajectory, the bill | [first-hour.md](start/first-hour.md) | [first-hour.zh.md](start/first-hour.zh.md) |
| Coming from Claude Code or Codex: what carries over, what is renamed, what does not exist | [coming-from-claude-code.md](start/coming-from-claude-code.md) | [coming-from-claude-code.zh.md](start/coming-from-claude-code.zh.md) |
| Raise a fish (养鱼) that only takes orders from you: QQ, WeChat and Feishu plugins, who they answer by default, how to lock them to you | [raise-a-fish-safely.md](start/raise-a-fish-safely.md) | [raise-a-fish-safely.zh.md](start/raise-a-fish-safely.zh.md) |

**fix/** — one symptom per page, reproduced before it was written.

| | English | 中文 |
|---|---|---|
| Boot fails with a wall of `AggregateError` | [boot-fails-with-a-wall-of-aggregateerror.md](fix/boot-fails-with-a-wall-of-aggregateerror.md) | [.zh.md](fix/boot-fails-with-a-wall-of-aggregateerror.zh.md) |
| Every `/api/*` request returns 403 | [every-api-call-returns-403.md](fix/every-api-call-returns-403.md) | [.zh.md](fix/every-api-call-returns-403.zh.md) |
| `dsh plugin add` installs the release before the one you just published | [plugin-add-installs-the-previous-release.md](fix/plugin-add-installs-the-previous-release.md) | [.zh.md](fix/plugin-add-installs-the-previous-release.zh.md) |

`build/` (writing a plugin) and `run/` (running dsh for other people) are the next two tracks. They are empty today; this table is the honest state of the repo.

## What changed in 0.1.0-rc.8

`0.1.0-rc.8` shipped 2026-08-19, two releases past the pages above. These four
notes are **read from the rc.8 source tree, not re-run on a machine** — that
distinction is the whole point of this repo, so it is stated rather than
blurred. The pages themselves still say rc.6 until somebody re-runs them.

- **`dsh web` now opens your browser.** It waits for the whole Loader tree to
  settle, then hands the canonical host URL to the OS. `--no-open` turns it
  off, and a non-empty `SSH_CONNECTION` or `SSH_TTY` suppresses it
  automatically, because over SSH the forwarded address belongs to your client.
  A failed handoff prints why and leaves the server running.
  (`apps/cli/reference/README.md`)
- **The Claude Code and Codex subagents are separate optional Bundles now.**
  `dsh plugin --profile <name> add @deepseek-ai/dsh-subagent-codex` — and the
  trap: **bundle membership is fixed at Profile start.** Adding or removing one
  changes the manifest on disk while the running Profile keeps the set it
  booted with, so you must restart that Profile. Ordinary edits to the Profile
  or to the home `cordis.patch.yml` still hot-reload; this one does not. On the
  next start each Bundle registers a *dormant* provider, and a copied Preset
  still has to enable the matching tool row itself.
  (`apps/cli/reference/README.md`, `packages/subagent/subagent-claude-code/README.md`)
- **`SubagentReportDelivery` renamed `'wakeup'` to `'next-step'`**, and the
  semantics moved with it: it now uses `Agent.steer()`, waking an idle parent
  or joining a running parent's nearest step boundary. Anything that passed the
  string `'wakeup'` breaks. (`docs/subsystems/subagent.md`)
- **The SQLite session store changed format incompatibly** for read, write, and
  fork performance. Budget for it before upgrading a machine that has sessions
  you care about. (release notes; `docs/subsystems/persistence.md`)

Two things the pages below depend on that did **not** move between rc.6 and
rc.8, checked file by file: the `/api` browser-trust fence
(`packages/client/connection/src/{index,api-request-trust,loopback-hostname}.ts`
are byte-identical) and the bundle-vs-plain-dependency rules in
`docs/user/develop/basic/publish.md`. So the 403 page and the composition model
below still hold.

## Start in 60 seconds

```sh
npx @deepseek-ai/dsh web
```

The Web UI comes up at `http://127.0.0.1:3080` — and from rc.8 on, in your
browser, unless you pass `--no-open`. Set the API key in Settings > Models
(hot-applies, no restart). To sanity-check a composition without booting:
`dsh --profile <name> --dump-config`.

## When to use, when to skip

Use these notes when a tutorial fails and you suspect the harness changed underneath it, or before you ship your first bundle. Skip them if you want stable reference documentation: that is the [official docs'](https://deepseek-harness.github.io/deepseek-harness/en/guide) job, and nothing here is guaranteed past the version each claim was verified against.

## The composition model in 30 seconds

- Everything is a Cordis plugin. A **bundle** is what you author and distribute (npm package with `dsh.bundle` in package.json); a **profile** is what a user boots (`dsh --profile <name>`). Nothing is both.
- Patch layers apply in order: bundle patches, then profile `cordis.patch.yml`, then `$DSH_HOME/cordis.patch.yml`, then each `--patch` flag. Later wins per row.

## Traps

1. **The `.dsh-plugin` manifest format is dead.** Removed 2026-08-09 with no migration (`.agents/notes/archived/simplification/2026-08-09-remove-repository-plugin.md`). Any tutorial teaching `.dsh-plugin` or `dsh-plugin-prepare` predates the removal. Current path: `dsh.bundle.patch` in package.json.
2. **`--patch` paths must be absolute.** <sub>**No longer true on `0.2.1-rc.5`, re-run 2026-11-02.** The `--patch` file itself can be a relative path, and so can a module `name:` inside it: dsh resolves that name against the patch file's own directory. The same `name: './pkgs/hello/hello.mjs'` loaded from two different working directories, and failed only when the patch file was moved somewhere it did not reach, with `dsh: warning: 1 entry did not activate` naming the patch-relative path and `ERR_MODULE_NOT_FOUND`; dsh then carried on booting. dsh's own guide still says the plugin path must be absolute (`docs/user/develop/basic/index.md:56` at `dsh-v0.2.1-rc.5`). An absolute path still works, so it is still the safe thing to write.</sub>  
    Original note (0.1.0-rc.5, 2026-08-13): a relative path fails (`docs/user/develop/basic/index.md`).
3. **Git installs execute code on your machine at install time, outside any sandbox.** The docs say so verbatim. Authors must ship a `prepare` script; users must allowlist the build via `allowBuilds` in the profile's `pnpm-workspace.yaml`, and should pin a commit SHA (`docs/user/develop/basic/publish.md`). This is not a corner case: of the 18 bundle-format plugins verified by [awesome-dsh-plugins](https://github.com/dshworks/awesome-dsh-plugins) on 2026-08-13, only 4 are on npm; the rest install via `dsh plugin --profile <p> add github:owner/repo` (a `#path:/subdir` suffix reaches monorepo subpackages).
4. **A patch replaces a row's entire `config`, with no deep-merge.** Overriding one field means restating the row's whole config. <sub>**Still true on `0.2.1-rc.5`, re-run 2026-11-02:** patching `session-title` with `config: { maxTitleBytes: 120 }` and running `--dump-config` leaves that one key; the row's shipped `fallbackMaxWords` and `fallbackMaxBytes` are gone.</sub>
5. **A package without `dsh.bundle` installs as a plain dependency** and activates no layer; you get a warning, not an error. <sub>**Still true on `0.2.1-rc.5`, re-run 2026-11-02:** `dsh plugin --profile t5 add file:<dir>` exits 0 and prints `dsh: warning: <name> declares no dsh.bundle — installed as a plain dependency, not a profile layer`.</sub>
6. **cordis.yml YAML tags:** `!!js` is allowed only under a plugin's `config` and an entry's `disabled`. Never `!js`, never elsewhere. <sub>**Still true on `0.2.1-rc.5`, re-run 2026-11-02:** `!js` fails the whole overlay at parse time (`YAMLException: unknown tag !<!js>`). `!!js` under `config` and `disabled` is accepted. `!!js` on `name:` parses, and then the row is switched off at boot: `dsh: disabling profile plugin row "t6c": its declared dsh requirements cannot be validated: name.startsWith is not a function`.</sub>
7. **Repo descriptions lag migrations; trust the manifest.** Seen in the wild 2026-08-13: `AshesofPlato/whale-girl`'s description still teaches the removed `.dsh-plugin` + config.yaml install while the repo itself already migrated to `dsh.bundle` (its README installs via `dsh plugin add github:...`). Verify against package.json, not the repo card.
8. **`dsh.plugin.json` is not a harness manifest.** The `omdsh-dev` plugin family ships one in every repo root; nothing in the harness source reads that file. It is third-party metadata for better-sidebar's own tab registry. The real install path is still `dsh.bundle` in package.json.
9. **npm versions are fragmented across the monorepo.** Still true &mdash; re-checked 2026-11-02: `@deepseek-ai/dsh` `latest` is `0.2.1-rc.5`, matching tag `dsh-v0.2.1-rc.5`, but `@deepseek-ai/dsh-agent` `latest` is still `0.1.0-rc.6` (its 0.2.1 build, `0.2.1-rc.5`, sits on `next`), and `@deepseek-ai/dsh-hooks-claude-code` `latest` is `0.0.1-rc.5`; `dsh-tools` and `dsh-llm` read `0.0.1-rc.1`. (Same `dsh-agent` lag on 2026-08-25 at `0.1.1-rc.2`; first recorded 2026-08-13 against tag `0.1.0-rc.5`, when `dsh` itself read `0.0.1-rc.5`.) Anchor compat claims to the harness release tag, not to whichever dependency version npm shows you.
10. **The newest release is not what `npx` installs.** <sub>**Same shape, checked 2026-12-19, with one twist.** `latest` and `next` both point at `0.3.0-rc.4`. It was published 2026-12-17 12:17Z on `next`, and `latest` followed between 2026-12-18 06:40Z and 13:01Z. `latest` had left the 0.2.2 line for `0.3.0-rc.1` between 2026-12-14 02:28Z and 06:31Z, two days after rc.1 went to `next`. npm records no time for a dist-tag move; both windows come from snapshots of the [docs mirror](https://github.com/thevibeworks/deepseek-docs)'s `dsh/npm.md`. The twist: `alpha` is `0.3.0-alpha.1` (2026-12-11), which is now *older* than `latest`. It lacks the six 0.3.0 upgrade guides that rc.4 carries, so `@alpha` is not the way ahead any more. What is ahead of `latest` is `master`: 12 of its upgrade guides are in no published release, among them the removal of the `workflow` and `ralph` tools (`docs/upgrade-guide/v0.3.0-rc.3/workflow-ralph-removal`).</sub>  
    <sub>**Same shape again, checked 2026-12-08.** `latest` and `next` both point at `0.2.2-rc.5`, so `npx @deepseek-ai/dsh` gives you the newest release candidate. Before that the trap held for a week: `0.2.2-rc.2` to `rc.5` went to `next` from 2026-11-12, and `latest` stayed `0.2.2-rc.1` until it moved to rc.5 between 2026-11-18 22:59Z and 11-19 08:54Z (two snapshots of the [docs mirror](https://github.com/thevibeworks/deepseek-docs)'s `dsh/npm.md`; npm records no time for a dist-tag move). The gap is on the `alpha` tag again: `0.2.3-alpha.4` (2026-12-05) is the commit `master` is on, and 110 of the 255 upgrade guides on `master` are not in rc.5, among them Node `^24.22.3 || >=26.13.1` (`docs/upgrade-guide/v0.2.3-alpha.1/node-24-22-3`) and React 19 for client plugins (`v0.2.3-alpha.2/react-19-client-runtime`).</sub>  
    <sub>**Changed shape 2026-11-02.** Since 2026-10-29 `latest` and `next` both point at `0.2.1-rc.5`, so `npx @deepseek-ai/dsh` gives you the newest release candidate again. The gap moved to the `alpha` tag: `0.2.2-alpha.2` (published 2026-10-27, cut from `master`) is the build master's docs describe. It declares `node >=24.9.0`, takes `ctx.tools.execute` as a batch, and drops `@deepseek-ai/dsh-tools/types`; rc.5 does none of that and runs on Node 22. If a doc page and your install disagree, check which of the three tags the page was written against.</sub>  
    <sub>**Reproduced again 2026-10-23, still true 2026-10-26.** `0.2.1-rc.3` was published 2026-10-23 07:54Z on `next`; `latest` stays `0.2.1-rc.2`, so `npx` installs rc.2. The gap is small this time: rc.3 is six commits after rc.2 (navigation entry customization, New Session reusing a blank Session again, and the API-key route following DeepSeek's `GET /models` listing, which rc.3 logs at boot as `model listing from https://api.deepseek.com/models loaded 2 model(s)` and rc.2 does not). The upgrade guides filed after rc.2 on `master` (Node 24.9, tool executor plugins, projection handles and more) are not in rc.3: at tag `dsh-v0.2.1-rc.3`, `docs/upgrade-guide/v0.2.1-rc.2/` holds one guide, `new-session-blank-reuse`, and `master` (at `22ddee3792`) holds twenty-three. The round before: `0.2.1-rc.2` sat on `next` from 2026-10-17 08:36Z until `latest` caught up on 2026-10-19.</sub>  
    Checked 2026-08-20: `@deepseek-ai/dsh` has `0.1.0-rc.8` published — on the `next` dist-tag, since 2026-08-19 — while `latest` still points at `0.1.0-rc.7`. So `npx @deepseek-ai/dsh` gives you rc.7 on a day when rc.8 has release notes, a GitHub tag, and a changelog. A plugin author reading the announcement and a user running the install line are on different versions. `npm view @deepseek-ai/dsh dist-tags` is the only honest answer to "what will I get"; use `@next` explicitly if you mean rc.8.

## Skills: Claude-compatible

dsh reads Anthropic-format `SKILL.md` skills, so skills written for Claude Code work as-is. Discovery roots, highest rank first (`packages/skill/skill-filesystem/README.md`):

| Rank | Path |
|---|---|
| 100 | `<projectRoot>/.dsh/skills` |
| 200 | `<projectRoot>/.agents/skills` |
| 300 | `Config.customSkillDirs` |
| 400 | `<dshHome>/skills` |
| 500 | `~/.agents/skills` (or `$DSH_AGENTS_HOME`) |

Rules: `<name>/SKILL.md` directory bundles or flat `<name>.md` files; **no nested discovery**. Frontmatter needs `name` + `description` (optional `whenToUse`, `disable-model-invocation`, `user-invocable`). Names must be kebab-case; a camelCase name silently drops the whole skill. Roots are live-watched; a skill authored mid-session appears immediately.

## Bring your Claude Code hooks

dsh ships an official bridge that runs an existing `hooks.json` faithfully. *2026-10-19:* `npx` now installs 0.2.1, where the bridge no longer comes with the CLI (on 0.2.0 it did): install it with its protocol peer, both pinned to your dsh version, or it never loads ([step 4](start/coming-from-claude-code.md#five-things-to-do-in-the-first-ten-minutes)):

```yaml
- dsh-hooks-claude-code:
    configPath: ./.claude/hooks.json
    pluginRoot: ./.claude/plugins/my-plugin
    projectDir: .
```

Supported events map to harness points: `SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Stop`, `SubagentStart`, `SubagentStop`. `${CLAUDE_PLUGIN_ROOT}` / `${CLAUDE_PROJECT_DIR}` substitution works, and `CLAUDE_PROJECT_DIR` is exported to hook processes.

Limits (as shipped): only `type: "command"` shell hooks run; `http` / `mcp_tool` / `prompt` / `agent` hooks are parsed and skipped with a warning. `updatedInput` rewrites are logged but not honored. Config is process-level (one `hooks.json` per run, not per session). Default timeout 10 minutes.

A Codex bridge exists too: regex-only matchers, snake_case payloads, only blocking decisions honored.

Native alternative: the harness's own typed interception points (`tools/pre-execute`, `ctx.tools.guard()`, `agent/turn-stopping`, and friends) are the canonical surface; the bridges exist for compatibility (`.agents/notes/archived/feature/2026-06-30-interception-extension-points.md`, under `implemented/` before 0.2.1).

## Themes: the gap

A theme registration API exists (`packages/client/ui-theme`), but third-party theme ids don't persist to settings: built-in preference is Light/Dark/System only, and there's no validation that an override set is complete. The community workaround is shipping skins as plugins that re-register at load (see `zhu1090093659/dsh-web-ui`). Know this before promising a user their theme survives a restart. For what exists today, see [awesome-dsh-themes](https://github.com/dshworks/awesome-dsh-themes).

## Sandboxing note

`@deepseek-ai/node-addon-landlock-run` is a standalone ~300-line C11 Landlock launcher (static musl), published separately and usable outside dsh for any harness that runs untrusted commands. Fail-closed by design: no platform package means the probe reports `unusable` and the consumer falls closed. Exit code 125 means launcher failure, though a child can also legitimately return 125.

## Links

- Official: [repo](https://github.com/deepseek-ai/deepseek-harness) · [docs](https://deepseek-harness.github.io/deepseek-harness/en/guide) · [landing](https://www.deepseek.com/harness/en/) · [Cordis paper](https://github.com/cordiverse/paper) · [Discord](https://discord.gg/Ycq5dCaS4)
- Community: [dsh.works](https://dsh.works) · [awesome-dsh-plugins](https://github.com/dshworks/awesome-dsh-plugins) · [awesome-dsh-themes](https://github.com/dshworks/awesome-dsh-themes) · [dshthemes.com](https://dshthemes.com)
- Badge: the official opt-in "powered by dsh" badge lives at `packages/experimental/skill-badge` from 0.2.1 (`packages/skill/skill-badge` before); install it and insert its row, the default composition leaves it out (brand blue `#4D6BFE`; don't restyle it, the asset says so).

## License

[CC BY 4.0](LICENSE). Attribution: dshworks/howto-dsh.
