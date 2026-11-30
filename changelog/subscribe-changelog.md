---
title: Subscribe - Changelog
post_excerpt: New major release. We removed the built-in demo feature in favour of speed and stability en user experience. Addressed minor bug fixes and enhanced the UI for the column selection
featured_image: _images/subscribe-module.jpg
taxonomy:
    category: changelog
    post_tag: changelog

---
3.0.10 | 2026-11-30
* Update | Form field explains that the same form ID must not be used in Contact, Subscribe and Popup together (duplicate the form under Forms instead)

3.0.9 | 2026-11-29
* Feature | **Form** select — pick any form (defaults to ID 2) for custom client forms (`subscribe_form`, same pattern as Popup)

3.0.8 | 2026-10-21
* Update | Section link still works when this module is listed in the footer only
* Feature | Eyebrow above the heading

3.0.6 | 2026-07-22
* Update | Subscribe always renders Gravity Forms **ID 2** (no ACF form picker override) (`public/partials/digifox-subscribe-display.php`)

3.0.5 | 2026-07-22
* Feature | **Custom Style** setting (Yes/No + CSS textarea), scoped to `.module-subscribe` like other Digifox modules (`public/class-digifox-subscribe-public.php`, `digifox-subscribe.php`)

3.0.4 | 2026-06-14
* Update | Client updates install from trimmed GitHub release zip (excludes `.md`, `.github`, `_images`, `.gitignore`)



3.0.3 | 2026-05-09
* Remove `subscribe_setting_text_align` from Subscribe settings and alignment-specific CSS; heading and intro follow theme `.module .head` (center) styles only.

3.0.2 | 2026-05-09
* Honour `subscribe_setting_text_align` so the heading and intro respect Left/Center; wrapper classes and public CSS for alignment.

3.0.1 | 2026-05-08
* Add public module documentation page, featured image, and GitHub Actions sync workflow for the Digifox documentation site.

3.0 | 2025-01-28
* Refactor for safety, performance and consistency.
* Add GH_UPDATE_TOKEN check for update checker.
* Conditional asset enqueue: styles/scripts only when module active.
* Restrict admin assets to Subscribe options page only.
* Fix GF field filter typo: subsribe_form_email → subscribe_form_email.
* Escape output in display partial; add ABSPATH check.
* Gravity Forms buttons now use Setup button colours (theme style-dynamic).

2.4 | 2023-10-19
* Fix broken the scroll when menu value is more than one word, thus includes a space.

2.3 | 2023-04-14
* New: Create "under construction" setup option.

2.2 | 2023-03-22
* Codespace: Update master to main branch

2.1 | 2023-03-22
* Fix: Remove hardcoded heading for testing.

2.0 | 2023-03-01
* First major rebuild
* Remove built-in demo
* Updated column selction interface
* Convert slug.
