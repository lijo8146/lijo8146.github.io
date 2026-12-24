# Lilly Jones, PhD: academic website

Research, teaching, publications, and mentorship associated with CIRES Earth Lab, ESIIL, and CU Boulder. Independent consulting is linked separately through Daear Consulting.

## Editing

- `index.html`: academic homepage.
- `profile.md`, `research.md`, `teaching.md`, `publications.md`, `contact.md`: content pages.
- `_layouts/default.html`: shared navigation, metadata, and footer.
- `_layouts/page.html`: content-page heading and body.
- `_data/navigation.yml`: navigation across all pages.
- `assets/css/site.css`: responsive screen and print styles using local system fonts.
- `CONTENT-REVIEW.md`: unpublished factual follow-up.

No browser scripts, analytics, remote themes, external fonts, or form services are required. The academic profile presents selected CV material. The supplied CV attachment, personal email, and location are not copied into the repository; academic contact uses the CU Boulder email.

## Preview and publication

With Ruby and Bundler installed, run `bundle install` and `bundle exec jekyll serve`. Open the local URL printed by Jekyll. Check wide and narrow layouts, keyboard navigation, internal links, and print output before publication.

Pushing to `main` triggers `.github/workflows/jekyll.yml` and publishes through GitHub Pages. Local edits do not publish the site. Build dependencies require internet during installation; the generated pages use a local stylesheet and system fonts.

Review publication and presentation statuses before publishing. Academic and independent projects must not be presented as institutionally endorsed without confirmation.
