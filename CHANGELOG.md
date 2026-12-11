# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.3.2] - 2026-12-04

### Changed

- Tested up to WordPress 7.2.

## [1.3.1] - 2026-11-17

### Security

- Updated the build tooling to clear all open Dependabot alerts: `@wordpress/scripts`
  34 → 37, `vitest` 3 → 5 and `jsdom` 25 → 29, plus npm `overrides` for patched
  `serialize-javascript`, `markdownlint-cli`, `katex` and `minimatch`. These are
  development dependencies only; the shipped plugin is unaffected.
- `npm audit` now reports 0 vulnerabilities.

### Changed

- Building the plugin now requires Node.js 22.22.2+, 24.15+ or 26+ (the range
  supported by `@wordpress/scripts` 37); the release workflows use Node.js 24.
- Added a Dependabot configuration that groups npm development dependency updates
  into a single weekly pull request.

## [1.3.0] - 2026-11-13

### Changed

- Requires WordPress 7.0 or later.
- The combined index honours Loupe Search's `loupe_search_is_indexable` filter,
  so posts marked as **Excluded** in Loupe Search (1.4.0+) — or vetoed by any
  custom rule — are never mirrored. Toggling the exclusion updates the combined
  index immediately.
- Published posts are now mirrored on `wp_after_insert_post` (after post meta is
  saved) rather than on `transition_post_status`, and the post is reloaded so
  a stale copy from a nested save can't re-add or overwrite it.
- Requires Loupe Search 1.4.0 or later.

### Fixed

- Works with Loupe Search 1.3.2 and later, which renamed its namespace to
  `Soderlind\Plugin\LoupeSearch` and bundles Loupe under
  `Soderlind\Plugin\LoupeSearch\Vendor`. The add-on still looked for the old
  class names, so its dependency check failed and it didn't load.

## [1.2.0] - 2026-09-01

### Added

- WordPress Abilities API integration. Two public, read-only abilities are
  registered on the hub site and discoverable through the standard Abilities
  registry: `loupe-cross-site/search` (full-text search across the combined
  index, with an optional `blog_id` filter) and `loupe-cross-site/get-post`
  (retrieve one publicly viewable post by its site and post ID).

### Security

- The combined index now excludes non-public post types, so a non-public custom
  post type can never be mirrored into the shared, unauthenticated index.
- The `loupe-cross-site/get-post` ability enforces per-object visibility on the
  target post's own site (published, public post type, not password protected)
  and returns a 404 for anything else, preventing disclosure of non-public
  content by guessing a site/post ID pair.

### Fixed

- REST search: `_formatted` values, and the `highlightStartTag`/`highlightEndTag`/
  `cropMarker` parameters, are filtered to inline highlight tags (`mark`, `em`,
  `strong`, `span`, `b`, `i`), so stored markup in a mirrored post can't reach
  the page as HTML.

## [1.1.1] - 2026-08-10

### Changed

- Rework the network settings reindex panel with a progress bar and clearer status.
- Improve reindex error handling and messaging.
- Update translation template (POT).

## [1.1.0] - 2026-08-08

### Added

- Automatic updates from GitHub releases via
  [soderlind/wordpress-github-updater](https://github.com/soderlind/wordpress-plugin-github-updater)
  (bundles `plugin-update-checker`).
- Internationalization: `languages/` POT, `i18n:*` build scripts, `i18n-map.json`,
  and text-domain loading for PHP and JS strings.

### Changed

- Block and network-settings app are now built from `src/` with
  `@wordpress/scripts` (`npm run build`), replacing the hand-written JS and
  `*.asset.php` files. Dependencies and cache-busting versions are generated;
  `build/` is git-ignored and produced by CI for release zips.

## [1.0.0] - 2026-08-08

First stable release.

### Added

- **Reindex now** button on the network settings screen: queues a background
  reindex via bundled **Action Scheduler** (one async job per participating
  site), with a `GET`/`POST /wp-json/loupe-cross-site/v1/reindex` endpoint and
  live progress polling. See [ADR 0005](docs/adr/0005-background-reindex-action-scheduler.md).
- Bundled `woocommerce/action-scheduler` as a runtime dependency (shipped in the
  release zip via `composer install --no-dev`).

### Changed

- Network settings screen rebuilt as a WordPress React app
  (`@wordpress/components`) backed by a `manage_network_options` REST endpoint
  (`GET`/`POST /wp-json/loupe-cross-site/v1/settings`): card layout, searchable
  site allow/block list, and inline save with a success notice.

### Fixed

- `Document_Builder` rebuilds its cached Loupe Search indexer when the blog
  context changes, preventing one site's post-type-keyed schema cache from
  leaking into another when several sites are reindexed in one request.

## [0.2.0] - 2026-08-08

Initial public release.

### Added

- Combined cross-site Loupe index across a multisite network, with one SQLite
  database per post type at a network-global path.
- In-context mirroring: each participating site mirrors its own published
  content into the combined index via lifecycle hooks (no `switch_to_blog`),
  reusing Loupe Search's document builder.
- Composite document identity (`{blog_id}_{post_id}`) with stored `blog_id`,
  `blog_name`, `url`, and `date` for cross-site attribution.
- Hub-only REST endpoint `POST/GET /wp-json/loupe-cross-site/v1/search`,
  mirroring Loupe Search's request/response schema plus a `blog_id` filter and
  facet.
- Network Admin settings: hub site, participation mode (all public / allowlist /
  blocklist), index language, and covered post types.
- Site lifecycle handling: purge a site's documents on delete, archive, spam, or
  when it becomes non-public.
- WP-CLI commands: `reindex`, `verify` (with `--repair`), and `purge`.
- Complete **Cross-Site Search** block: site and post-type facets (with counts),
  sorting (relevance/newest/oldest/title), match highlighting with cropped
  snippets, per-result site/type/date metadata, loading/empty/error states, and
  full block-inspector configuration.
- Filters: `loupe_cross_site_is_participating`, `loupe_cross_site_document`, and
  `loupe_cross_site_db_path`.
- Test suites: PHP (Pest + Brain Monkey) and JavaScript (Vitest + jsdom).

[Unreleased]: https://github.com/soderlind/loupe-cross-site-search/compare/1.3.1...HEAD
[1.3.1]: https://github.com/soderlind/loupe-cross-site-search/compare/1.3.0...1.3.1
[1.3.0]: https://github.com/soderlind/loupe-cross-site-search/compare/1.2.0...1.3.0
[1.1.0]: https://github.com/soderlind/loupe-cross-site-search/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/soderlind/loupe-cross-site-search/compare/0.2.0...1.0.0
[0.2.0]: https://github.com/soderlind/loupe-cross-site-search/releases/tag/0.2.0
