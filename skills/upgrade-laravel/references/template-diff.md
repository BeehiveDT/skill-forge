# Laravel Template Diff & Peer Propagation

Sync application boilerplate against `https://github.com/laravel/laravel`.

## 1. Prepare reference repo
Create an isolated temporary directory with `mktemp -d` and clone `https://github.com/laravel/laravel.git` with the branches/tags needed (`{current}.x`, and `{next}.x` for major upgrades). Remove this directory in the final cleanup step.

## 2. Excluded repository metadata
Always exclude `laravel/laravel` repository-management files from baseline detection, file listings, and diffs (including additions, edits, deletions, and renames crossing the exclusion boundary). Never apply them, and never modify or delete the project's own copies:
- `.github/`
- `CHANGELOG.md`
- `.styleci.yml`
- `README.md`
- `LICENSE`, `LICENSE.md`
- `CONTRIBUTING.md`
- `SECURITY.md`
- `CODE_OF_CONDUCT.md`

Enforce structurally with git pathspecs on every diff:
```bash
git diff <from>..<to> -- . \
  ':(exclude).github' \
  ':(exclude)CHANGELOG.md' \
  ':(exclude).styleci.yml' \
  ':(exclude)README.md' \
  ':(exclude)LICENSE' \
  ':(exclude)LICENSE.md' \
  ':(exclude)CONTRIBUTING.md' \
  ':(exclude)SECURITY.md' \
  ':(exclude)CODE_OF_CONDUCT.md'
```

Keep development and application skeleton files (`.editorconfig`, `.gitattributes`, `.gitignore`, `.env.example`, `phpunit.xml`, `composer.json`, `package.json`, `vite.config.js`) **inside** normal three-way diffing.

## 3. Detect baseline commit (`{current}.x` pass)
Re-estimate the **baseline** commit on every run without storing tracking files in the project:
1. Compare low-customization skeleton files present in the project (`bootstrap/app.php`, `artisan`, `public/index.php`, `phpunit.xml`, `config/*.php`, `.gitignore`, `app/Models/User.php`) against `{current}.x` tags/commits to find the candidate with the smallest diff.
2. Cross-check with the project's git history (initial commit or prior upgrade commit) and `composer.lock` framework version.
3. Proceed directly when evidence uniquely identifies the baseline; confirm with the user via the interactive ask tool only when ambiguity affects the resulting diff.

If the project is already aligned with `{current}.x` HEAD, note zero template changes and move on. For the cross-major pass (`{current}.x → {next}.x`), use the `{current}.x` commit synced in Step 3 as `<from>`.

## 4. Three-way diff resolution
Account for **every** file in the excluded-filtered diff before finishing the pass.

### File existence matrix

| Base (`<from>`) | Local | Upstream (`<to>`) | Action |
|---|---|---|---|
| Exists | Deleted | Modified | Preserve project's deletion (raise a compatibility note only if required by the new major version). |
| Absent | Absent | Added | Apply directly when clearly applicable and conflict-free; ask via interactive ask tool for opinionated or optional additions. |
| Absent | Exists | Added | Compare content; resolve via hunk rules below. |
| Exists | Modified | Deleted | Ask user via interactive ask tool with a recommendation. |
| Exists | Unmodified | Deleted | Remove file. |

### Hunk-level rules (file exists locally and upstream)
- **Untouched hunk**: apply directly.
- **Non-overlapping hunks** in the same file (no semantic conflict): merge directly.
- **Identical change already present**: skip.
- **Conflicting hunk or semantic conflict across hunks**: summarize template intent vs. local customization, give a concrete recommendation, and ask via the interactive ask tool.
- **Coupled changes**: when the user declines an optional template feature or toolchain migration, also skip coupled changes in other files that depend on the declined change.
- **`composer.json`**: merge template updates (scripts, PHP/framework constraints, dev tooling) together with Compatibility Preflight decisions while preserving project dependencies and custom repositories.

## 5. Propagate conventions to peer files
Whenever an applied template change updates a structural or stylistic convention in a skeleton archetype (e.g., `app/Models/User.php`, `app/Http/Controllers/Controller.php`, `database/factories/UserFactory.php`, `database/seeders/DatabaseSeeder.php`, `tests/TestCase.php`, `config/*.php`):
1. Scan all **peer files** of that archetype in the project (e.g., every model in `app/Models/`).
2. Apply the same convention directly wherever it clearly applies; ask via the interactive ask tool only when applicability or runtime behavior is ambiguous.
3. Account for every peer file of every modified archetype.
