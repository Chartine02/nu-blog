# Noella's Blog

Personal blog built with [Jekyll](https://jekyllrb.com/) and hosted on [GitHub Pages](https://pages.github.com/).

## Local Development

### Prerequisites

- Ruby 3.1.x (required for `github-pages` gem compatibility)
- Bundler

```bash
# On macOS with Homebrew:
brew install ruby@3.1
export PATH="/opt/homebrew/opt/ruby@3.1/bin:$PATH"
```

### Setup

```bash
bundle install
```

### Preview locally

```bash
bundle exec jekyll serve
```

Then open [http://localhost:4000](http://localhost:4000) in your browser.

## Structure

```text
├── _config.yml       # Site configuration
├── _posts/           # Blog posts (YYYY-MM-DD-title.md)
├── index.md          # Home page
├── about.md          # About page
├── projects.md       # Projects page
└── resources.md      # Resources page
```

## Adding Content

- **New post**: Create a file in `_posts/` named `YYYY-MM-DD-your-title.md`
- **New page**: Create a `.md` file at the root with front matter

## Deployment

Push to the `main` branch — GitHub Pages builds and deploys automatically.
