---
title: Review - Changelog
post_status: publish
post_excerpt: New major release. We removed the built-in demo feature in favour of speed and stability en user experience. Addressed minor bug fixes and enhanced the UI for the column selection
featured_image: _images/review-module.jpg
taxonomy:
    category: changelog
    post_tag: changelog

---
3.0.1.8 | 2026-11-30
* Fix | Guard `get_review_option_value()` so shared CSS regeneration can run more than once in a request

3.0.1.7 | 2026-11-30
* Feature | Optional **Initials Fallback** — when enabled, reviewers without a photo show name initials in the same portrait size and shape (`review_setting_initials`)
* Update | Section link still works when this module is listed in the footer only
* Feature | Eyebrow above the heading

3.0.1.5 | 2026-07-15
* Feature | Review name, title, and company allow intentional line breaks via `<br>` (`wp_kses`)

3.0.1.4 | 2026-06-14
* Update | Client updates install from trimmed GitHub release zip (excludes `.md`, `.github`, `_images`, `.gitignore`)



3.0.2 | 2026-05-08
* Add public module documentation page, featured image, and GitHub Actions sync workflow for the Digifox documentation site.

3.0.1 | 2026-01-28
* Fix: Use ACF context 'option' (not 'options') for get_field so option values load correctly

3.0 | 2026-01-28
* Replace Slick slider with Digifox slider
* Added star rating support (full/half/empty)
* Added dots/arrows pagination options
* Added cache-busting versions for public CSS
* Cleaned unused assets and legacy files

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
