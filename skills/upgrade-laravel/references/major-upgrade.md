# Major Version Upgrade (`{current}.x → {next}.x`)

Use this reference only on the **major** branch after `{current}.x` is up to date and verified.

## 1. Fetch official Upgrade Guide
Fetch the authoritative Markdown source:
1. Primary: `https://raw.githubusercontent.com/laravel/docs/{next}.x/upgrade.md`
2. Fallback: `https://laravel.com/docs/{next}.x/upgrade`

Read the entire guide before editing cross-major code.

## 2. Pre-update changes
Combine these edits before running `composer update` so `composer.json` is updated once and boot blockers are cleared up front:
1. **Cross-major template diff**: run [`references/template-diff.md`](template-diff.md) from the synced `{current}.x` commit to `{next}.x` HEAD, including **peer files** propagation.
2. **Dependency constraints**: update `laravel/framework` and compatible first-party/third-party/dev constraints in `composer.json` per the Compatibility Preflight plan. Leave constraints of unrelated packages untouched.
3. **Boot-blocking Upgrade Guide items**: apply high-impact changes from `upgrade.md` that would prevent the app from booting or resolving service providers under `{next}.x`.

## 3. Run Composer update
Run full `composer update` via the detected runtime so Composer resolves all dependencies onto `{next}.x`.

**Boot-failure fallback (exception only)**: if Composer installs `{next}.x` packages but `artisan package:discover` or post-update scripts fail because remaining app code still expects `{current}.x`:
1. Run `composer update --no-scripts` to complete dependency resolution.
2. Complete the Upgrade Guide fixes in Section 4.
3. Re-run the skipped Composer scripts (`composer dump-autoload` and `@php artisan package:discover --ansi`) and confirm the application boots cleanly.

## 4. Post-update exhaustive Upgrade Guide audit
With `{next}.x` installed in `vendor/`, walk through **every** section of `upgrade.md` (High, Medium, Low impact, and optional/noteworthy changes) against the actual codebase:
- Search the project for every affected API, class, method signature, config key, trait, or behavior.
- Apply every required change not already completed in Section 2.
- For optional items or behavior changes with trade-offs, present a concise summary + recommendation and confirm via the interactive ask tool.

Every section in `upgrade.md` must be accounted for—none silently skipped.
