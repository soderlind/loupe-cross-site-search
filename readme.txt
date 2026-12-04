=== Loupe Cross-Site Search ===
Contributors: perssoderlind
Tags: multisite, search, loupe, cross-site, network
Requires at least: 7.0
Tested up to: 7.2
Requires PHP: 8.3
Requires Plugins: loupe-search
Stable tag: 1.3.2
License: GPL-2.0-or-later
License URI: http://www.gnu.org/licenses/gpl-2.0.txt

Cross-site search for WordPress multisite. Maintains one combined Loupe index across sites and exposes a search endpoint on a hub site.

== Description ==

Loupe Cross-Site Search is an add-on to [Loupe Search](https://wordpress.org/plugins/loupe-search/). It lets a single query return ranked results from many sites in a WordPress multisite network.

Rather than querying each site's index separately at search time, the add-on maintains **one combined Loupe index** across the participating sites (one SQLite database per post type) and exposes a single search endpoint on a designated **hub site**.

**How it works**

* **Combined index.** Documents from every participating site are mirrored into one index, so ranking and pagination are a single, native operation.
* **In-context mirroring.** Each site mirrors its own posts into the combined index from within its own request context (no `switch_to_blog`), reusing Loupe Search's document builder so each site's options and filters apply.
* **Site attribution.** Each document stores its `blog_id`, site name, and URL, so results link correctly across the network and can be filtered or faceted by site.
* **Public, published content only** — matching what Loupe Search itself exposes.

**Features**

* Network-wide combined search index built on Loupe Search.
* Public REST endpoint on the hub site, mirroring Loupe Search's request/response schema plus a `blog_id` filter and facet.
* WordPress Abilities API integration: public `loupe-cross-site/search` and `loupe-cross-site/get-post` abilities for AI agents and automation.
* Participation control: all public sites, an allowlist, or a blocklist.
* WP-CLI commands to reindex, verify/repair drift, and purge a site.
* A complete Cross-Site Search block: site and post-type facets, sorting, highlighted snippets, pagination, and result attribution.

**Developer documentation**

The REST API, search block, extension filters, and WP-CLI commands are documented in the [developer guide](https://github.com/soderlind/loupe-cross-site-search/blob/main/docs/developer.md). See also the [architecture overview](https://github.com/soderlind/loupe-cross-site-search/blob/main/docs/architecture.md).

== Installation ==

1. Install and network-activate [Loupe Search](https://wordpress.org/plugins/loupe-search/) 1.4.0 or later.
2. Upload the `loupe-cross-site-search` folder to `/wp-content/plugins/`, or install through the Plugins screen.
3. **Network-activate** Loupe Cross-Site Search.
4. Go to **Network Admin → Settings → Cross-Site Search** and set the hub site, participation, index language, and post types.
5. Build the initial index with WP-CLI:

   `wp loupe-cross-site reindex`

== The search block ==

The plugin ships a ready-to-use Cross-Site Search block. Add it to any page or post on the hub site (or a same-origin site) and visitors can search the whole network from the front end.

The block provides:

* Debounced search-as-you-type with a clear button and loading state.
* Site and post-type facets (checkboxes with live counts) that filter results, with a "Clear filters" control.
* Sorting: Relevance, Newest, Oldest, or Title.
* Highlighted, cropped snippets for matched terms.
* Per-result site badge, post-type label, and date.
* Pagination and a result count with query timing.
* Empty, loading, and error states with ARIA live regions.

Every part is configurable from the block inspector: heading, placeholder, results per page (1-50), which facets to show, default sort, and excerpt/date/highlighting toggles.

On subdomain networks the block makes a cross-origin request to the hub site; place it on the hub site, use a subdirectory network, or add CORS headers. To build your own UI instead, query the REST endpoint directly.

== Frequently Asked Questions ==

= Does this work on a single-site install? =

No. It requires a WordPress multisite network. On single site, use Loupe Search directly.

= Do I still need Loupe Search? =

Yes. Loupe Cross-Site Search is an add-on and requires Loupe Search to be active on the network. Sites without a ready Loupe Search index are skipped.

= Which sites are searched? =

By default, all public sites. You can instead choose an allowlist or a blocklist in Network Admin → Settings → Cross-Site Search.

= Where is the search endpoint? =

On the hub site you designate: `POST /wp-json/loupe-cross-site/v1/search`. Search is public and returns published content only.

= How do I keep the index in sync? =

Content is mirrored in real time as posts are published, updated, unpublished, trashed, or deleted. After bulk changes or settings changes, run `wp loupe-cross-site reindex`, and use `wp loupe-cross-site verify --repair` to reconcile any drift.

= Can I use the search block on a subdomain multisite? =

The block queries the hub site's endpoint. On subdomain networks this is a cross-origin request and may be blocked by CORS unless the block is on the hub site (or you add CORS headers). Subdirectory networks are same-origin and work out of the box.

== Changelog ==

= 1.3.2 =
* Tested up to WordPress 7.2.

= 1.3.1 =
* Security: Updated the development build tooling to clear all open Dependabot alerts. The shipped plugin is unaffected.
* Changed: Building the plugin now requires Node.js 22.22.2+, 24.15+ or 26+.

= 1.3.0 =
* Requires WordPress 7.0 or later, and Loupe Search 1.4.0 or later.
* Changed: Posts excluded in Loupe Search, or vetoed by the `loupe_search_is_indexable` filter, are never mirrored to the combined index.
* Changed: Published posts are mirrored after post meta is saved.
* Fixed: Works with the renamed Loupe Search namespace (1.3.2+).

= 1.2.0 =
* Added: WordPress Abilities API integration. Two public, read-only abilities are registered on the hub site: `loupe-cross-site/search` (full-text search across the combined index) and `loupe-cross-site/get-post` (retrieve one publicly viewable post by site and post ID).
* Security: The combined index now excludes non-public post types, so a non-public custom post type can never be mirrored into the shared, unauthenticated index.
* Security: The `loupe-cross-site/get-post` ability enforces per-object visibility on the target post's own site (published, public post type, not password protected) and returns a 404 otherwise, preventing disclosure of non-public content by guessing a site/post ID pair.

= 1.1.1 =
* Rework the network settings reindex panel with a progress bar and clearer status.
* Improve reindex error handling and messaging.
* Update translation template (POT).

= 1.1.0 =
* Automatic updates from GitHub releases (bundles plugin-update-checker).
* Internationalization: languages/ POT, i18n build scripts, and text-domain loading.
* Block and network-settings app are now built from src/ with @wordpress/scripts.

= 1.0.0 =
* First stable release.
* Reindex now button on the network settings screen: background reindex via bundled Action Scheduler with live progress.
* Network settings screen rebuilt as a WordPress React app (@wordpress/components).
* Bundled Action Scheduler as a runtime dependency.
* Fixed cross-site schema-cache leakage when several sites are reindexed in one request.

= 0.2.0 =
* Initial release: combined cross-site index, in-context mirroring, hub REST endpoint with `blog_id` filter/facet, participation controls, WP-CLI reindex/verify/purge, and a complete Cross-Site Search block (facets, sorting, highlighting, pagination).
