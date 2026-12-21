---
name: upgrade-laravel
description: Upgrade a Laravel application to the latest minor or next major version by syncing laravel/laravel template diffs, updating dependencies, and exhausting the official Upgrade Guide.
disable-model-invocation: true
metadata:
  author: Lucas Yang
  version: "2026.12.19"
---

# Upgrade Laravel

Upgrade the target Laravel application cleanly. Leave all changes uncommitted in the working tree for the user to review, and leave zero upgrade-tracking files or metadata in the project.

## Steps

### 1. Working tree & scope
1. Run `git status --porcelain` first. If any changes exist (staged, unstaged, or untracked), report them and confirm with the user via the interactive ask tool before proceeding.
2. Detect the project's PHP/Composer runtime (Sail, Docker, Herd, or native `php`/`composer`) and use it for all PHP, Artisan, and Composer commands.
3. Read `composer.json` and `composer.lock` to identify the current `laravel/framework` version and PHP constraint.
4. Parse the invocation argument (or ask via the interactive ask tool if omitted):
   - `minor`: upgrade within `{current}.x` to the latest minor/patch.
   - `<major>` (a major version number, e.g. `13`): upgrade from `{current}.x` to `{target}.x`.
     - If `<major> == current + 1`: proceed with the major upgrade flow.
     - If `<major> > current + 1`: stop and confirm upgrading one major version at a time (`{current + 1}` first, then re-run for subsequent majors).
     - If `<major> == current`: treat as `minor` within `{current}.x`.
     - If `<major> < current`: stop; downgrades are unsupported.

**Done when**: working tree is cleared to proceed, runtime is known, and mode + final target version are confirmed.

### 2. Compatibility preflight
Read [`references/compatibility.md`](references/compatibility.md) and verify compatibility against the **final target** (for `12 → 13`, verify Laravel 13 before touching Laravel 12).
- On **Hard Stop**, stop immediately with zero edits to the project and report all blockers and user options.

**Done when**: PHP, extensions, framework, first-party, third-party, dev, transitive, and local packages are all verified compatible or upgradeable to the final target.

### 3. Upgrade current major to latest minor (`{current}.x`)
1. Read [`references/template-diff.md`](references/template-diff.md). Clone `laravel/laravel` into a `mktemp -d` directory, detect the **baseline** commit on `{current}.x`, apply the filtered diff up to `{current}.x` HEAD, and propagate convention changes to **peer files**.
2. Run a full `composer update` within `{current}.x` constraints (adjusting constraints only if required by the Laravel upgrade) and confirm the installed version.
3. Run basic verification using whatever the project already provides (e.g., `artisan --version`, `artisan route:list`, existing Composer scripts, test suite). Do not prescribe a specific test runner. Fix any upgrade-induced failures and re-run.

**Done when**: every non-excluded `{current}.x` template diff file and applicable peer file is accounted for, Composer resolves on latest `{current}.x`, and basic verification passes.

- If mode is **minor**, jump to Step 5.
- If mode is **major**, continue directly to Step 4 without creating a commit.

### 4. Upgrade to next major (`{next}.x` — major mode only)
Read [`references/major-upgrade.md`](references/major-upgrade.md) and execute the cross-major pass using the `{current}.x` commit synced in Step 3 as the template baseline:
1. **Pre-update**: apply the `{current}.x → {next}.x` template diff + peer-file propagation (per [`references/template-diff.md`](references/template-diff.md)), `composer.json` constraint bumps, and Upgrade Guide changes required for dependency resolution or booting.
2. **Update**: run a full `composer update` (use the `--no-scripts` fallback in `references/major-upgrade.md` only if old app code blocks `artisan package:discover` during install).
3. **Post-update audit**: exhaust every section of the official Upgrade Guide against the codebase and installed `{next}.x` framework.
4. **Verify**: run the project's existing basic verification, fix any upgrade-induced failures, and re-run.

**Done when**: every non-excluded cross-major diff file, every applicable peer file, and every Upgrade Guide section is accounted for, Composer installs `{next}.x`, and basic verification passes.

### 5. Clean up & report
1. Remove the temporary directory created with `mktemp -d`.
2. Verify `git status` shows only intended project changes (no tracking files, no stray temp artifacts, no commits created).
3. Report a concise summary: detected baseline, resolved conflicts, propagated peer files, installed versions, Upgrade Guide items applied (if major), and verification results.

**Done when**: temporary directory is removed and final report is delivered.
