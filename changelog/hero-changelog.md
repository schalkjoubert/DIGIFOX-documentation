---
title: Hero - Changelog
post_excerpt: We added a new faature. You can now add an small logo / icon above the title as an overlay.
featured_image: _images/hero-module.jpg
taxonomy:
    category: changelog
    post_tag: changelog

---
3.0.9 | 2026-11-30
* Feature | Optional **Heading Size (Desktop)** and **Heading Size (Mobile)** in pixels; empty keeps the default heading size (`hero_setting_heading_size_desktop`, `hero_setting_heading_size_mobile`)
* Feature | Optional **Content Max Width** in pixels for Hero text only; empty keeps full-width content; respects Centre and Left alignment (`hero_setting_content_max_width`)
* Update | Long Hero headings wrap within the content column without horizontal overflow
* Update | Section link still works when this module is listed in the footer only
* Fix | Video no longer flashes a leftover poster while it loads
* Feature | The first image in Image/s is shown until the video is ready
* Feature | Eyebrow above the heading

3.0.6 | 2026-07-30
* Feature | CTA buttons: Colour (Default/Light/Dark) × Style (Fill/Outline) × Size (Large/Small)

3.0.5 | 2026-07-01
* Feature | Per-button **Style** and **Colour** for Hero CTAs: fill / outline and default / white / black on button 1 and button 2 (`acf-json/group_669763fe67215.json`, `public/partials/digifox-hero-display.php`)
* Feature | **Content alignment** setting: left-align hero text and buttons within the site container (`hero_setting_content_align`, `public/partials/digifox-hero-display.php`, `public/css/digifox-hero-public.css`)
* Update | Hero buttons use theme `digifox_module_button_class()` and shared `module-buttons` styles

3.0.4 | 2026-07-01
* Feature | **Header offset** setting (`hero_setting_viewport`): Below header vs Full screen — controls whether module height excludes the header and whether the hero starts at the top of the viewport (`acf-json/group_6697640dc1d5a.json`, `public/partials/digifox-hero-display.php`, `public/js/digifox-hero-public.js`)
* Update | Full screen mode adds `module-viewport-full` class; height JS applies to all height percentages when offset is Below header

3.0.3 | 2026-06-14
* Update | Client updates install from trimmed GitHub release zip (excludes `.md`, `.github`, `_images`, `.gitignore`)



3.0.3 | 2026-05-08
* Add public module documentation page, featured image, and GitHub Actions sync workflow for the Digifox documentation site.

3.0.2 | 2026-04-25
* Fix | Use theme module-link resolver (no dependency on Banner plugin)

3.0 | 2026-01-28
* Update hero image to gallery (single image = static, multi = crossfade)
* Move hero scripts to JS file (no jQuery)
* Clean unused assets and legacy partials
* Cache-busting versions for public CSS/JS
* Header-aware height when height 100% (three scenarios):
  * Scenario 1: Order 1 + Header delay Yes → 100% browser height
  * Scenario 2: Order 1 + Header delay No → 100% browser height minus large header
  * Scenario 3: Order 2+ → 100% browser height minus small header

2.4.9 | 2024-06-04
* Fix: Add Scroll to custom module option

2.4.7 | 2024-01-15
* Fix: Move Delay header feature to global settings

2.4.6 | 2024-01-13
* Fix: Overlay background not showing up since introduction if "logo option"
* New: Add option to hide the Header initially wehn thge logo is included in the slide.

2.4.5 | 2023-10-20
* Fix same issue as 2.4.4. but related to the optional CTA

2.4.4 | 2023-10-19
* Fix: broken the scroll when menu value is more than one word, thus includes a space.

2.4.3 | 2023-07-31
* Update access token

2.4.1 | 2023-07-14
* New: We added a new feature. You can now add an small logo / icon above the title as an overlay.

2.3 | 2023-04-14
* New: Create "under construction" setup option.

2.2 | 2023-03-30
* Feature: Add scroll option to contact module
* Fix: Smooth scroll

2.1.4 | 2023-03-27
* Fix: Minto bug fix

2.1.3 | 2023-03-26
* Fix: Minto bug fix

2.1.2 | 2023-03-25
* Fix: Update Callt oaction colour values

2.1.1 | 2023-03-23
* Fix: Update Height Control

2.1 | 2023-03-22
* Fix: Remove hardcoded heading for testing.

2.0 | 2023-03-01
* First major rebuild
* Remove built-in demo
* Updated column selction interface
* Convert slug.
