# PeptideTrack website

Standalone site for App Store **Privacy Policy** and **Support** URLs.

## Local preview

```bash
cd website
python3 -m http.server 8080
```

Open http://localhost:8080

## Publish with GitHub Pages (this repo)

1. Copy (or move) the contents of `website/` into the repo’s `docs/` publish folder **or** create a separate Pages repo.
2. Easiest for this project: enable Pages from a dedicated `gh-pages` branch / separate repo.

### Recommended: separate GitHub Pages repo

```bash
# from website/
git init
git add .
git commit -m "Add PeptideTrack privacy and support site"
# create + push (example)
gh repo create 369-digital/peptidetrack-site --public --source=. --remote=origin --push
# then: Settings → Pages → Deploy from branch main / root
```

Live URLs will look like:

- `https://369-digital.github.io/peptidetrack-site/`
- `https://369-digital.github.io/peptidetrack-site/privacy/`
- `https://369-digital.github.io/peptidetrack-site/support/`

Use those two latter links in App Store Connect.

## Email

Pages currently use `support@369.digital`. Update that address in:

- `privacy/index.html`
- `support/index.html`
