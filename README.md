# Biscuits for Cheese

Source for [pjohnkeane.github.io](http://pjohnkeane.github.io): a blog about
product management, UX and creativity by John Keane, plus an online CV.
Built with Jekyll and published through GitHub Pages.

## Contents
- `_posts/` – posts (2015 onward), plus `_posts/tumblr/` for posts migrated
  from the old Tumblr blog (biscuitsforcheese.co.uk, 2011–2015)
- `_drafts/` – unpublished drafts, including raw Tumblr HTML exports
- `post/`, `tumblr_files/` – legacy Tumblr post pages and images, kept so
  old links and images still resolve
- `john_keane_cv.md` – CV, served at `/cv/`
- `_layouts/`, `_includes/`, `assets/` – templates, partials, CSS (Tufte-style), JS, fonts

## Running locally
    bundle install
    bundle exec jekyll serve --drafts

Then open http://localhost:4000.

## Writing a post
Add `_posts/YYYY-MM-DD-title.md` with `layout: post`, `title` and `tags`
front matter. Permalinks are `/:year/:month/:title/`.

## Notes
- Analytics (`google_analytics`) and comments (`disqus`) in `_config.yml`
  are placeholders and currently unused.
- The About page is disabled (`aboutPage: false`).
