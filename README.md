# config-platform-override (PHP 8.2.37 platform probe)

## Feature exercised
Composer platform-package handling tied to the PHP 8.2.37 runtime:
`require.php` pinned to `>=8.2.37 <8.3`, `ext-json`/`ext-mbstring`
(require) and `ext-ctype` (require-dev) platform requirements, and
`config.platform` faking `php` and `ext-*` as `8.2.37`.

Trigger: PHP 8.2.37 release (category `bundled_pm_change`).
Catalog pattern: `config-platform-override` (also covers
`platform-packages` and `require-dev-scope`).

## Expected dependency tree
Root `qa-detection/platform-php-8-2-37` (direct deps from
`composer.json`):

| Package                    | Version | Scope | Depth      |
|----------------------------|---------|-------|------------|
| monolog/monolog            | 3.5.0   | main  | direct     |
| symfony/polyfill-mbstring  | 1.28.0  | main  | direct     |
| psr/log                    | 3.0.0   | main  | transitive |
| mockery/mockery            | 1.6.7   | dev   | direct     |
| hamcrest/hamcrest-php      | 2.0.1   | dev   | transitive |

- Edges: monolog/monolog -> psr/log; mockery/mockery ->
  hamcrest/hamcrest-php.
- All sources are Packagist (`registry`, GitHub zipball dist URLs).
- Platform packages MUST NOT appear as nodes: `php`, `ext-json`,
  `ext-mbstring`, `ext-ctype`, and the transitive `lib-pcre`
  (from mockery/mockery).
- The faked `config.platform` values (8.2.37) must not leak into
  the tree.
- Versions are normalized in the lock as `v1.28.0` / `v2.0.1`;
  the tree uses the bare form.

## Mend config
Bucket B — no .whitesource (composer.json platform.php covers it).

## Resolver notes (UA php.md)
- UA removes only the `php` key when building direct/child
  lists. `ext-*` and `lib-*` keys are NOT filtered in the documented
  algorithm, so Mend may surface `ext-json`, `ext-mbstring`,
  `ext-ctype` or `lib-pcre` as phantom nodes. That is the failure
  mode this probe targets; the expected tree excludes them.
- `php.includeDevDependencies` defaults to false; the dev scope
  (mockery, hamcrest) only appears with it set to true.
- `composer.lock` is present, so no pre-step is needed
  (`php.runPreStep=false` is fine).
- `symfony/polyfill-mbstring` provides `ext-mbstring`, so
  root `ext-mbstring` is satisfiable either way.

## Authoring caveats
- The lockfile is hand-authored; the `content-hash` was computed
  from composer.json using Composer's Locker algorithm (md5 of the
  relevant keys incl. `config.platform`).
- Package versions are real. Commit references were written from
  memory without registry access, so they may not match Packagist
  exactly. Treat them as informational; Mend keys on name+version.
