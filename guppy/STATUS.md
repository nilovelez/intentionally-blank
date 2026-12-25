# Status

Version 4.0 is released on GitHub (tagged `v4.0` at commit 51d5694) and live in the WordPress.org theme directory (uploaded on 2026-12-08). The uploaded files are identical to the GitHub release zip. It requires PHP 8.2 and WordPress 6.1 and is tested up to WordPress 7.2. The theme is flagged as a special case in the theme directory, so it does not go through Theme Check.

Pending: the new `style.css` description (and the matching `readme.txt` text) is in the repo and ships with the next version; there is no other change that needs a release.

The front end stays the same blank page, only lighter; 4.0 is about the editing experience: block editor, classic editor and page builders, used directly or through AI tools. Supported page builders: Elementor, Beaver Builder, SiteOrigin, WPBakery (Visual Composer) and Brizy. Divi is not supported: Divi 4 adds its assets to every page and Divi 5 only ships as a theme. Milestones:

1. Front end review: done.
2. Editor styles: done (`assets/css/editor-style.css` for the classic editor, `theme.json` for the block editor).
3. Page builders: done (`templates/builder-preview.php` and `assets/css/builder-preview.css` for builder previews; builder layout assets removed from the blank page).
4. Theme directory listing: done (`readme.txt` and the new `style.css` description, which ship with the next version).
5. GitHub repository: done (`README.md`, `CHANGELOG.md`, banner, social preview, repository description and topics).
6. Release 4.0: done (GitHub release and theme directory upload).

## Log

Newest entries first. One per work session, brief.

- 2026-12-25: All 4.0 milestones done. Status set to inactive at Nilo's request: no active development.
- 2026-12-25: Rewrote the `style.css` description (approved by Nilo; it mentions headless use, AI agents and the editor) and aligned the descriptions in `README.md` and `readme.txt`. No release needed for now: the new description ships with the next version. Nilo added the GitHub repository topics (wordpress, wordpress-theme, headless-wordpress, blank-theme, minimalist, block-editor, page-builder, elementor).
- 2026-12-22: Version 4.0 is live in the theme directory. Nilo added the project icon in `docs/` (kept out of the theme zip). Set the 128×128 version as the Guppy icon. Added a banner (1544×500) at the top of `README.md` and a GitHub social preview image (1280×640), both red with the book icon; Nilo uploaded the social preview in the repository settings.
- 2026-12-08: Nilo uploaded 4.0 to the theme directory, with the old `style.css` description. Checked that the files in the theme SVN (`4.0/`) are identical to the GitHub release zip. Themes and plugins now go live six hours after upload. Updated the Studio CLI to 2.5.0 (same as the app) and the Studio site to WordPress 7.2.
- 2026-12-08: WordPress 7.2 is out. Compared it with 7.1.5 on Playground: the same front-end HTML for visitors, admin pages without PHP errors, the same block editor styles. Raised "Tested up to" to 7.2, moved the `v4.0` tag to 51d5694, rebuilt the zip and published 4.0 as the final GitHub release. The Studio site is still on the old WordPress: the Studio CLI (2.2.0) no longer matches the Studio app and needs updating first.
- 2026-11-23: Retested Playground issue WordPress/wordpress-playground#4615 (constants lost with several workers, found while working on 4.0) on Playground CLI 3.1.66: fixed (0 failures in 18 starts, against 18 of 18 on 3.1.65). Nilo closed the issue. `blueprint.json` keeps `rewrite-wp-config` until the wp-agentic-workflow skill decides on that rule. Aligned `CLAUDE.md` and `README.md` with the skill's theme rules (2026-11-17).
- 2026-11-16: Page builders. Added editor support for Beaver Builder, SiteOrigin and WPBakery (Visual Composer); Brizy needs no code (tested by Nilo on a live site). The blank page no longer loads Elementor, Beaver Builder, SiteOrigin or WPBakery layout assets (Canvas and other builder templates keep them). Added `builder-preview.css` and moved the CSS to `assets/css/` and the preview template to `templates/`. Dropped Divi. Looked into Playground previews in the theme directory: an unfinished, hidden feature, not worth it for now. Playground CLI `@latest` works again. Moved the `v4.0` tag to e0e4668 and rebuilt the zip; Nilo updates the GitHub pre-release.
- 2026-11-14: Version 4.0 prepared. Reviewed `readme.txt` and `style.css`, moved the changelog to `CHANGELOG.md` and the readme to `README.md`, removed the duotone SVG filters and the wlwmanifest link on WordPress 6.1 and 6.2, tested the zip on the minimum and latest versions and published the v4.0 pre-release. Version 3.3 is live in the theme directory.
- 2026-11-14: Version 4.0, milestones 1 to 3. Front end cleanup (front page down from 15.8 KB to about 0.6 KB), `theme.json` and classic editor styles, Elementor editor support with a separate preview template. Found and worked around a Playground CLI multi-worker bug that corrupted the test sites' databases. Created the Studio site (`~/Studio/intentionally-blank`, theme linked from the repo).
- 2026-11-14: Version 3.3. Added the development environment (Playground blueprint, WPCS and PHPCompatibilityWP via Composer, `.gitattributes` to keep development files out of the zip), fixed the WPCS formatting issues in `functions.php`, raised the minimum to PHP 8.2 and WordPress 6.1, tested up to 7.1. Deleted the old Git tags (their zips included development files), tested the release zip on Playground (WordPress 6.1 + PHP 8.2 and WordPress 7.1.4 + PHP 8.4) and published the v3.3 GitHub release. Approved in the theme directory, pending deployment.
- 2026-11-14: guppy/STATUS.md created.
