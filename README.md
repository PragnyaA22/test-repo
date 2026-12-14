# test-repo

A small playground repository used to practice Git workflows (pushing, pulling, and adding new files) and to host a single-page portfolio site.

## Contents

| Path                  | Description                                              |
| --------------------- | -------------------------------------------------------- |
| `agent/index.html`    | Personal portfolio page (single-file HTML/CSS/JS)        |
| `another-file.md`     | Test markdown file used to practice pushing changes      |
| `test file.txt`       | Notes on pushing and pulling a repository                |

## Portfolio site

`agent/index.html` is a self-contained, responsive portfolio with:

- Hero section with intro and call-to-action buttons
- About section with stats
- Skills chips
- Project cards
- Contact section and footer
- Dark theme, smooth scrolling, and hover effects

No build step or dependencies are required — it is plain HTML, CSS, and a few lines of JavaScript.

### Run it locally

Serve the `agent` directory with Python's built-in HTTP server:

```bash
python3 -m http.server 8000 --directory agent
```

Then open <http://localhost:8000/> in your browser. Stop the server with `Ctrl+C`.

## Working with this repository

```bash
# clone
git clone <repo-url>
cd test-repo

# make changes, then
git add .
git commit -m "Describe your change"
git push

# keep your copy up to date
git pull
```

## Notes

- Keep changes small and commit often.
- The portfolio was scaffolded with [OpenCode](https://opencode.ai).
