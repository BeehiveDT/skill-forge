# Compatibility Preflight

Verify the **final target** is achievable before modifying any project file.

## 1. Check scope
Inspect every layer against the target Laravel release (for major upgrades, fetch requirements from `https://raw.githubusercontent.com/laravel/docs/{next}.x/upgrade.md` first):

- **PHP**: target minimum PHP version vs. actual project runtime and `composer.json` `config.platform.php`.
- **PHP extensions**: required extensions in the active runtime.
- **Laravel framework**: target `laravel/framework` constraint and sub-requirements.
- **First-party & third-party packages**: latest stable releases supporting the target PHP + Laravel versions.
- **Dev packages**: PHPUnit, Pest, Collision, Pint, etc.
- **Transitive dependencies**: mutually compatible constraint resolution.
- **Local / custom repositories**: `path` and `vcs` repositories declared in `composer.json` (inspect their local `composer.json` directly; do not rely solely on Packagist).

## 2. How to verify
Do not judge compatibility from currently installed versions alone—an older installed version may have a newer compatible release. Combine:
1. `composer.json` and `composer.lock` inspection + published release metadata (Packagist / local repo `composer.json`).
2. `composer prohibits` (`why-not`) to pinpoint conflicting constraints.
3. Temporary dry-run simulation: copy `composer.json` into a `mktemp -d` directory, update target Laravel/compatible constraints in the copy, **rewrite any relative `path` repository URLs to absolute paths** so they resolve from `/tmp`, and run:
   ```bash
   composer update --dry-run --no-interaction --no-scripts
   ```
   Remove the temp directory afterward.

## 3. Classification

| Status | Meaning | Action |
|---|---|---|
| **Compatible** | Current version already supports target | Proceed. |
| **Updatable** | Compatible release exists within current constraint | Let `composer update` resolve. |
| **Needs constraint bump** | Stable compatible release exists outside current constraint | Include in upgrade plan; confirm via interactive ask tool if it brings extra breaking changes. |
| **Incompatible** | No stable release supports target PHP or Laravel | **Hard Stop**. |
| **Unverifiable** | Insufficient info to confirm compatibility | Pause, report what is unknown, and ask how to proceed. |
| **Environment mismatch** | Active PHP version or extensions do not meet requirement | **Hard Stop**. |

## 4. Hard Stop rules
When any item is **Incompatible** or **Environment mismatch**, stop immediately with zero edits to any project file. Present:
1. A table of each blocker (package or runtime, latest stable version, supported range, target version).
2. The user's options: wait for maintainer support, fork and add support themselves, or replace with an alternative package (or upgrade PHP/extensions for environment mismatches).

Never resolve a Hard Stop on your own: do not fork or edit third-party or sibling workspace packages, remove or swap packages, switch to dev branches, add Composer aliases, pass `--ignore-platform-reqs`, or alter the PHP runtime. Leave those decisions for the user to handle as a separate task.
