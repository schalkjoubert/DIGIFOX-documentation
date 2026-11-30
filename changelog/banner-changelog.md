---
title: Banner - Changelog
post_status: publish
post_excerpt: New Module with call to action and optional parallax background.
featured_image: _images/banner-module.jpg
taxonomy:
    category: changelog
    post_tag: changelog

---
3.0.1 | 2026-11-30
* Feature | Optional **Minimum Height** in pixels — sets a section floor without clipping content; empty keeps auto height (`banner_setting_min_height`)
* Update | Section link still works when this module is listed in the footer only
* Feature | Eyebrow above the heading

3.0.0.7 | 2026-07-30
* Feature | CTA buttons: Colour (Default/Light/Dark) × Style (Fill/Outline) × Size (Large/Small)

3.0.0.6 | 2026-07-22
* Fix | Banner opacity overlay sits above Setup **Background Texture** (and below text/buttons): overlay moved off the background stack onto `.banner-overlay` (`public/partials/digifox-banner-display.php`)

3.0.0.5 | 2026-07-22
* Feature | **Custom Style** setting (Yes/No + CSS textarea), scoped to `.module-banner` like other Digifox modules (`public/class-digifox-banner-public.php`, `digifox-banner.php`)

3.0.0.4 | 2026-06-14
* Update | Client updates install from trimmed GitHub release zip (excludes `.md`, `.github`, `_images`, `.gitignore`)



3.0.1 | 2026-05-08
* Add public module documentation page, featured image, and GitHub Actions sync workflow for the Digifox documentation site.

3.0.0.3 | 2026-04-25
* Fix | Remove legacy admin footer script (prevents undefined function errors after module-link refactor)

3.0.0.2 | 2026-04-25
* Refactor | Move “link to module” registry + stable-key resolver into theme so links work without Banner plugin

1.10 | 2024-06-03
* Feature | Add Scroll Option to Any Module

1.9 | 2023-10-20
* Fix same issue but related to the optional CTA

1.8 | 2023-10-19
* Fix broken the scroll when menu value is more than one word, thus includes a space.

1.7 | 2023-07-31
* New: Upadte Access Token

1.6 | 2023-04-14
* New: Create "under construction" setup option.

1.5 | 2023-04-04
* Fix: Create universal containers for head, heart and feet.

1.4 | 2023-03-30
* Fix: Call to action retrieving ACF subfield

1.3 | 2023-03-30
* Feature: Add options to scroll to module

1.2 | 2023-03-28
* Fix overlay default color value. Set to null if no color is selected.

1.1 | 2023-03-22
* Fix: Hide button container when now url selected.

1.0 | 2023-03-04
* First Public Release

0.2 | 2022-12-05
* Add parallax background option
* Add opacity to color overlay

0.1 | 2022-11-21
* New banner Plugin
