# Changelog

All notable changes to this theme are documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versioning: [SemVer](https://semver.org/).

## [1.19.0] - 2026-12-16

### Added
- **Pricing table:** a Columns option. Auto (default) fits plans to the available width as before; 3 columns fixes three plans per row above 960px. Tablet and mobile are unchanged.

### Changed
- **Anchor links** jump straight to their section. Smooth scrolling is removed because its slow start felt like a pause after the click.

## [1.18.4] - 2026-12-11

### Fixed
- **Meta tags:** the theme's description and Open Graph tags are left out when Drift: SEO is active, as they already are for Yoast, Rank Math, AIOSEO and SEOPress.

## [1.18.3] - 2026-11-28

### Fixed
- **App cards:** the "Free on WordPress.org" status no longer runs out of the card on narrow cards. The icon / suite / status row now wraps, so the status drops onto its own line when there isn't room.

## [1.18.2] - 2026-11-28

### Added
- **aggregateRating** in the app SoftwareApplication schema: the plugin's WordPress.org star rating (`ratingValue` 0–5, `ratingCount`, `bestRating` 5, `worstRating` 1), from Drift: Ticker. It's left out until the plugin has at least one rating. With it, app pages are eligible for Google's software rich result (stars in search).

## [1.18.1] - 2026-11-28

### Changed
- **App hero:** apps that are free on WordPress.org (status `wporg` with a `drift_wporg_slug`) show **Get support**, linking to the plugin's WordPress.org support forum in a new tab, instead of Book a demo. Every other app keeps Book a demo / Register interest → `#contact`.

### Fixed
- **Footer logo alt text:** an uploaded footer logo now has `alt="Drift Creative Systems"` (from `drift_brand_name()`). Unlike the header logos it isn't inside a labelled link, so the empty alt left it unnamed. `drift_logo()` takes an optional `$alt`. The header logos are unchanged.

## [1.18.0] - 2026-11-28

### Added
- **SoftwareApplication schema** on app pages. Yoast only outputs WebPage and Organization, so `single-drift_app.php` prints its own JSON-LD block: name, url, `applicationCategory` WebApplication, `operatingSystem` WordPress, `softwareVersion`, `downloadUrl` and `sameAs` (the WordPress.org page), and a £0 GBP offer. Built by `drift_app_schema()` in `inc/apps.php`.
- The version and WordPress.org URL come from **Drift: Ticker**, so the schema only prints for apps that are live on WordPress.org. Apps that aren't there (paid, demo, coming soon) get none, which keeps us from claiming a price, version or download link we can't back up. It isn't printed on `/roadmap/` either.

### Changed
- **Footer column labels** (Suites, Blog, Get in touch, Newsletter) are now `<p class="foot__label">` instead of `<h2>`, so they no longer clutter the page outline. Each link list points to its label with `aria-labelledby`, so screen readers still name the group. They look the same as before.

## [1.17.1] - 2026-11-27

### Added
- **Tidal** in Drift Settings → Footer → Social links, with a line icon of the Tidal mark.

### Upgrade
- Run ACF Sync for Drift Settings (only needed for the select to show Tidal without the theme filter).

## [1.17.0] - 2026-11-26

A visual "Add module" picker when ACF Extended is active.

### Added
- **Module picker:** with **Advanced Custom Fields: Extended** active, "Add module" opens a modal with a thumbnail for each module, 4 to a row, and category tabs: Intros, Apps, Content, Media, People & proof, Calls to action. Without ACF Extended the normal ACF menu is used, so nothing breaks.
- **Thumbnails:** a wireframe SVG per module in `assets/images/modules/{layout}.svg`, drawn in the Drift colours by `bin/module-thumbnails.py`. A .jpg/.png/.webp with the same name (e.g. a real screenshot) takes priority. Served by `drift_acfe_module_thumbnail()` in `inc/acf.php`.

### Upgrade
- Run ACF Sync for Page modules.

## [1.16.0] - 2026-11-26

A Logos module for the labels, artists and agencies we work with.

### Added
- **Logos module** (`logos`): eyebrow, heading, intro, accent, then a repeater of logos (image, optional dark-mode image, name = alt text, optional website link that opens in a new tab). Up to 5 logos sit in one centred row. 6 or more become a slider: 5 per view on desktop, 4 / 3 / 2 on smaller screens, prev / next buttons beside the heading (disabled at the ends, hidden when everything fits), swipe and keyboard scrolling. **Greyscale** (on by default) shows logos in grey until hovered.
- Slider script in `assets/site.js` (`bonsai_syncLogos`). Without JS the row still scrolls sideways.

### Upgrade
- Run ACF Sync for Page modules (new Logos layout).

## [1.15.0] - 2026-11-19

A blog: a posts page, category pages and single post styling, plus a Blog column in the footer.

### Added
- **Posts page and archives** (`index.php`): set Settings → Reading → Posts page (live site: "Blog", `/blog/`). Shows a card grid with the featured image, category · date, title, excerpt and "Read →", with All / category filter pills when more than one category is in use. Category, tag and date archives and search use the same layout. Pagination: "← Newer" / "Older →".
- **Single posts:** "Blog · Category · date" above the title, a link back to all posts at the end, and prose styles for figures, videos, code blocks and inline code (block library CSS is dequeued, so these weren't styled before).
- **Footer Blog column:** "Latest posts" plus a link per category in use. Shows only once there's a published post. Uncategorised is never listed.
- Helpers in `inc/setup.php`: `drift_blog_url()`, `drift_blog_categories()`, `drift_post_category()`, `drift_has_blog_posts()`.

### Notes
- These files were applied to the live site through the theme file editor on 2026-11-19 while the theme was still on 1.14.0, so releasing 1.15.0 changes nothing on the live site except the version number.

## [1.14.0] - 2026-11-19

Works with the new **Drift: Ticker** plugin: live WordPress.org stats for the free plugins. Everything below is inactive until Ticker is installed and a plugin is live on WordPress.org, so the site looks the same until then.

### Added
- **Status "Free on WordPress.org"** (`wporg`). Drift: Ticker sets it on an app when its plugin is approved on WordPress.org. Counts as available (cards say "See it", the Stats module's "Apps available now" includes it) and shows as a text label with the suite dot, like "Available now".
- **App pages:** a stats strip under the status ("1,240 downloads · 100+ active installs · ★ 4.9 (12)") and a **Download free from WordPress.org** button first in the button row. When it shows, **Book a demo** / **Register interest** steps down to the outline style so the download is the one solid button.
- **App cards:** the same stats, smaller, under the platform tags (no button: the card is already a link).
- **Stats module:** new "Counted from Apps" choices from Ticker (WordPress.org downloads "across N free plugins", number of free plugins, active installs, average rating, last 30 days) through a new `drift_stats_counted` filter. They count the module's Accent suite, else the page's suite, else every plugin.

### Upgrade
- Run ACF Sync for App details (new status choice). Install Drift: Ticker and add each free plugin's WordPress.org slug to its app.

## [1.13.0] - 2026-11-04

Ready for Google Ads: separate thank-you URLs per app, ads landing pages, and a clearer call to action on app pages.

### Added
- **Thank-you pages** (Drift Settings → Contact → Thank-you page). After a successful send, demo requests go to `/{thank-you page}/demo/{app}/` (e.g. `/thank-you/demo/surface/`) and general enquiries to the thank-you page itself, so Google Ads and GA4 can count each app's demo requests on their own. The page gets `noindex`, a `drift_enquiry` dataLayer event (`enquiry_type`, `app`) and the app in the tab title. An unknown app slug is a 404. Blank setting = the old in-place "Thanks, message sent" message. Honeypot hits go to the general thank-you URL, never an app's.
- **Page settings → Ads landing page** (`page_landing`): hides the header menu, footer columns and social links, the logo stops being a link, and a "Book a demo" button stays in the bar. Legal links stay.
- **Contact module → App** (`app`): fixes the form to one app and hides the "Interested in" list.
- Enquiry emails include the page the form was sent from.

### Changed
- "Interested in" options are grouped by suite and post the app slug (old title values still work).
- **Book a demo** in the header and footer jumps to the form on the current page when it has one (app pages, pages with a Contact module), instead of always going to the home page.
- **App pages:** the status ("Demo available", "Live") is a text label with the suite dot on its own line, not a solid pill next to the buttons. **Book a demo** / **Register interest** is now the accent button; "View demo" moves to the outline style.
- Live / demo status on app cards is a text label too.
- **Footer:** the Apps column is now **Suites**: each suite with a landing page (WP Suite first) plus "Free WordPress plugins" (`{WP Suite page}#free`). The full app list got too long.

### Upgrade
- Run ACF Sync for Page modules, Page settings and Drift Settings.
- Create a Thank-you page (built from modules, "Hide from search engines" on), then pick it under Drift Settings → Contact. Rewrite rules flush by themselves.
- Google Ads: conversion = page URL contains `/thank-you/demo/surface/`.

## [1.12.0] - 2026-10-29

### Added
- **Cookie settings** link in the footer legal links, after the privacy policy. Opens the CookieScript consent banner (`CookieScript.instance.show()`). Added after the "Footer legal links" menu items, or after the core privacy policy link when no menu is set.

### Fixed
- Encore flow label now says "Drift Hub" instead of "Airtable".

## [1.11.0] - 2026-10-28

### Added
- **Table → Width** (`width`): Wide (default, unchanged) or **Prose width**, which puts the table in the Content module's reading column with a text-sized heading and the lead as a normal paragraph. Next to Content modules or other prose tables the section padding goes, so the gap matches the spacing inside Content text and a policy page reads as one document.
- **Table → Wrap long values** (`wrap`): value cells wrap instead of staying on one line. Off by default; always on for Prose width. Tables still scroll sideways on phones.

### Upgrade
- Run ACF Sync for the Page modules field group. Existing tables stay Wide with no wrapping.

## [1.10.0] - 2026-10-28

### Added
- **Table** module (`table`): price lists, comparisons and worked examples. First column = bold label with an optional muted detail line, then up to three value columns (empty ones are left out), optional highlighted rows for totals or bundle prices, and small print. Black header row like the pricing PDFs; scrolls sideways on phones. Two Table modules in a row sit close together, so one heading can cover both.
- **Page settings → Hide from search engines** (`page_noindex`): noindex, follow on the page (core, Yoast and Rank Math robots tags) and leaves it out of the core and Yoast sitemaps. For proposal pages sent by link.

### Changed
- Buttons that link to a `.pdf` get the `download` attribute, so a "Download the proposal" button saves the file instead of opening a viewer.

### Upgrade
- Run ACF Sync for the Page modules and Page settings field groups.

## [1.9.3] - 2026-10-28

### Added
- Copyright and company details in the README, and a copyright line in the theme header. Theme Author is now Drift Creative Systems (was The Bonsai Digital Collective). No visible change: the footer already shows the company details.

## [1.9.2] - 2026-10-28

### Changed
- Footer credit now reads "Theme by The Bonsai Digital Collective", linked to bonsaidigitalcollective.co.uk (was "Built in Devon by The Bonsai Digital Collective").

## [1.9.1] - 2026-10-28

### Added
- **Company details** in the footer bottom bar: Drift Creative Systems Ltd registration number and registered office. Edit under **Drift Settings → Company details** (`footer_company`); left blank, it shows the Drift Creative Systems Ltd details.

### Upgrade
- Run ACF Sync for the Drift Settings field group.

## [1.9.0] - 2026-10-28

### Added
- **Suite tiles** module (`suite_tiles`): one tile per suite in its colour, with tagline, app icons and names, an "available / coming" count and a link to the suite's landing page. Content is automatic; the editor picks the suites and their order.
- **Drift Settings → Suites**: tagline and landing page per suite (`drift_suite_details()`).
- **Page suite** (Page settings sidebar): tints the page in a suite's colour (`body.page-suite-{key}`). Module accents left blank follow it, and App suites / Roadmap modules default to that suite. Suite landing pages use this.
- **Platforms** on apps (WordPress plugin, Self-hosted, Desktop app, Web app), shown as tags on cards and app pages. App suites gets an optional **platform filter** (jQuery, `aria-pressed` buttons, announces the result).
- **Roadmaps.** Each app has a **Roadmap** box (item, stage Now / Next / Later / Shipped, target quarter, shipped date, note). Shown on the app page (`#roadmap`), on the app's own page at `/apps/{app}/roadmap/`, and in the new **Roadmap** module, which shows every app's items with an optional suite filter. The `/roadmap/` page has its own canonical and title, is `noindex` below 5 items and returns 404 when the app has none.
- **Stats** module (`stats`): numbers counted from Apps (apps, available, suites, platforms) plus your own.
- `drift_app_short_name()`: app name without the "Drift:" prefix, used on suite tiles and roadmap labels.

### Changed
- "WP Agency Kit" is now **Agency Kit**. Same key (`agency`) and colour, so no app data changes.
- Module accent selects can be left blank to use the page suite (`drift_accent_style( '' )` now returns no style instead of Music). Saved values are unchanged.
- App suites with no suite rows shows the page suite, or every suite on pages without one. The suites repeater is no longer required.
- The app page "←" link goes to the suite's landing page when one is set.

### Upgrade
- Rewrite rules are flushed once (option `drift_create_rewrites`) so `/roadmap/` URLs work. Run ACF Sync for the changed field groups.

## [1.8.0] - 2026-10-26

### Added
- **Mailing list sign-up (Brevo double opt-in).** New **Drift Settings → Newsletter** tab: Brevo API key, list ID (defaults to 2), double opt-in template ID, the page people land on after confirming, footer on/off, footer heading and text, button text and the thank-you message. Brevo emails a confirmation link, and people only join the list once they click it. `inc/newsletter.php` (admin-post handler → Brevo `contacts/doubleOptinConfirmation`, nonce, honeypot, errors logged), form in `parts/newsletter.php`.
- **Footer sign-up column** (`#newsletter`), after "Get in touch". On by default once Brevo is set up.
- **Newsletter sign-up** page module (`newsletter`): eyebrow, heading, lead, Anchor ID (default `#signup`).
- `DRIFT_BREVO_API_KEY` in `wp-config.php`, if defined, overrides the API key field.

### Changed
- Brand black is now `#08090B` (was `#000`).

## [1.7.0] - 2026-10-09

### Added
- **Social links** in the footer. Drift Settings → Footer → Social links: pick a network (Instagram, Facebook, X, LinkedIn, YouTube, TikTok, Bluesky, Spotify, Tidal, SoundCloud, GitHub, Email) and add the profile URL (or an email address). They show as round line icons under the footer tagline, in the order set. Empty = no icons. `drift_social_networks()` / `drift_social_links()` in `inc/social.php`.

## [1.6.0] - 2026-10-09

### Added
- **Dark mode.** The site follows the visitor's OS light / dark setting. A sun / moon toggle in the header (right of "Book a demo"; left of the burger on mobile) overrides it, and the choice is remembered (`localStorage` key `drift-theme`). A small inline script in `<head>` (`inc/setup.php`) applies a saved choice before first paint, so there's no flash.
- **Header logo (dark mode)** upload on Drift Settings → Brand (`header_logo_dark`). Used in dark mode when a Header logo is set; blank = the built-in SVG logo in dark mode.
- `theme-color` meta for each colour scheme.

### Changed
- All CSS now reads theme tokens (`--bg`, `--fg`, `--muted`, `--surface`, `--band`, `--band-fg`…) instead of `--black` / `--white`. Light mode looks the same as before. Dark values are listed in DESIGN.md §2.
- In dark mode the black bands (spotlight, CTA, footer, featured card / plan, hero tile, app icon) lift to `#17181A` so they still stand off the page.
- The flow illustration, full-width image overlays and video frames keep fixed colours in both themes.

## [1.5.0] - 2026-10-09

### Added
- **Header logo**, **Footer logo** and **Hero logo** uploads on Drift Settings → Brand (`header_logo`, `footer_logo`, `hero_logo`). Header and footer logos replace the whole lockup (mark and "DRIFT" text); the hero logo replaces the mark inside the black tile. Blank = the built-in SVG logo, as before. `drift_logo()` (`inc/brand.php`) renders them.

## [1.4.0] - 2026-10-10

### Added
- **App avatar** upload (`drift_icon`, App details): a square PNG, WebP or JPG that fills the rounded tile on app cards and the app page hero. `drift_app_icon()` renders the tile.
- **Cards** module: icon image upload per card, filling the small tile.

### Changed
- Apps without an avatar show the app's initial (the name after "Drift: ") in the tile instead of an emoji.
- Fresh installs no longer seed app emoji.

### Removed
- Emoji fields: **Emoji** on App details (`drift_emoji`) and **Icon** (emoji text) on Cards module cards. Existing emoji values stay in the database but are no longer shown.
- `.card__emoji` / `.app__emoji` classes, renamed `.card__icon` / `.app__icon`.

## [1.3.0] - 2026-10-09

### Added
- **Team** post type (`drift_team`, `inc/team.php`): admin-only (no public URLs). Title = name, featured image = photo, Page Attributes → Order = display order.
- **Team details** ACF field group: role, optional suite (sets the accent), bio, and up to five links (LinkedIn, website, email). Field names are the meta keys, read with `drift_team_meta()` so they work without ACF.
- **Testimonials** post type (`drift_testimonial`, `inc/testimonials.php`): admin-only. Title = name, featured image = headshot, plus quote, role and company (**Testimonial details** ACF group, read with `drift_testimonial_meta()`).
- **Testimonials** page module (`modules/testimonials/`): quote cards in 1, 2 or 3 columns. Shows all, the first N in order, or picked testimonials.
- **Video** page module (`modules/video/`): a YouTube/Vimeo link or an uploaded MP4/WebM, with heading, intro, poster, caption and narrow/wide width. YouTube/Vimeo are click-to-play: nothing loads from them until the play button is pressed, then `youtube-nocookie.com` / Vimeo `dnt=1` is used (`drift_video_embed_url()`, `assets/site.js`).
- **Full-width image** page module (`modules/full_image/`): edge to edge or page width; natural ratio or short/medium/tall crop with a focal point; optional caption; optional overlay eyebrow, heading, text and buttons with position and darkening options.
- **Team** page module (`modules/team/`): eyebrow, heading, intro and member cards (photo or initials, name, role, suite, "Read bio" toggle, links). Shows everyone in order, picked members, or one suite only; 3 or 4 columns.

### Changed
- **Cards** module: card text is now a rich text (WYSIWYG) field and the title is optional. A linked card with no title uses its link text as the clickable line. Links inside card text stay clickable. Existing plain-text card text carries over.

## [1.2.0] - 2026-10-09

### Added
- **Cards** page module (`modules/cards/`): eyebrow, heading, intro and a 2/3/4-column grid of either your own cards (icon, title, text, optional link) or chosen Apps (empty = all apps; the current app is left out on app pages). Optional buttons underneath.
- **Pricing table** page module (`modules/pricing/`): plans with a free-text price ("£29", "From £499", "POA"), period, short description, feature list (one per line) and button. A highlighted plan is shown in black with an optional badge. Optional small-print line.
- **Footer legal links** menu location (Appearance → Menus), shown beside the copyright line. Falls back to the Privacy Policy page set in Settings → Privacy.

### Changed
- Apps can be built with **Page modules**. The app hero (App details) still shows first and holds the H1; modules replace the editor body. Apps with no modules still show their old editor content.
- The editor is hidden on Apps, like Pages. The excerpt (card text) stays.
- On app pages, the automatic contact form is skipped when the app has a Contact module, and the Contact module preselects the current app.
- Footer base line is now a flex row (`div.foot__base`) holding the copyright and the legal menu.

## [1.1.0] - 2026-10-08

### Added
- **Content** page module (`modules/content/`): heading and a full-toolbar WYSIWYG block in the reading-width column. As the first module it prints the page's H1, using the page title when the heading is empty; further down it's an H2.
- `drift_layout_has_h1()`, used by `page.php` and `front-page.php` so a page that starts with a Content module doesn't get a second H1.

### Changed
- The WordPress content editor is hidden on Pages (Page modules field group, `hide_on_screen: the_content`). Pages are built only from modules. Pages with no modules still show any existing editor content on the front end.

## [1.0.0] - 2026-10-03

First public release.

### Added
- Automatic theme updates from GitHub releases (`inc/updates.php`, Plugin Update Checker 5.7 via Composer, `vendor/` committed). New versions appear under Dashboard → Updates.
- ACF Flexible Content page builder (`page_modules`) on Pages, with modules in `modules/{layout}/`: Hero, App suites, App spotlight, Split text, Image + text, FAQ (with optional FAQPage JSON-LD), CTA band, Contact form.
- Per-module CSS (`modules/{layout}/module.css`), enqueued only on pages that use the module.
- **Drift Settings** ACF options page: brand line, footer tagline, footer links, contact recipient and copy, default meta description.
- ACF JSON sync (`acf-json/`) for the Page modules, App details and Drift Settings field groups.
- Front page seeding: Home gets modules that recreate the original layout (fresh installs and 0.2 upgrades, once, only if it has none).
- Admin notice when ACF Pro is inactive; front page falls back to hero + apps + contact.
- Anchor ID field on modules for in-page links.
- Contact form shows an error when `wp_mail()` fails, and logs it.
- `parts/app-suites.php`, shared by the module and the fallback.
- Project docs: README, DESIGN.md, CHANGELOG, MEMORY.md, CLAUDE.md, llm-instructions.txt.

### Changed
- `functions.php` split into `inc/` files (setup, acf, apps, brand, meta, contact, modules, upgrade).
- App details meta box replaced by an ACF field group using the **same meta keys**, so no data migration is needed.
- Brand line moved from Customiser → Brand to Drift Settings (Customiser value still used as fallback).
- `front-page.php` and `page.php` render page modules; pages without modules show their editor content.
- Hero, spotlight and about styles moved out of `assets/site.css` into module CSS. `.about__grid` renamed `.split__grid`.
- `assets/site.js` rewritten in jQuery (now depends on `jquery`).
- Meta description / OG tags are skipped when Yoast, Rank Math, AIOSEO or SEOPress is active.

### Removed
- Custom "App details" meta box and its save handler (replaced by ACF).
- Customiser "Brand" section.

### Fixed
- Footer GitHub link pointed to a non-existent account (`Drift-Apps`); it now goes to https://github.com/drift-creative-systems.

## [0.2.0]

### Added
- Product suites (Music, WP Agency Kit, SEO) with per-suite accents; cards grouped by suite.

### Changed
- Per-app colours replaced by the suite accent (optional override).

## [0.1.0]

### Added
- Initial theme: Apps CPT, hardcoded home page, app pages, contact form, brand assets.
