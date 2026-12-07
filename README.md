# qw3rty-swe1.github.io

The project website for **qw3rty**, a typeracing-style math game for Massachusetts 4th graders. This site covers the project's background, deliverables, assignments, and team. It is served at <https://qw3rty-swe1.github.io>.

The site is plain HTML, CSS, and a little vanilla JavaScript. There is no build step: edit a file, commit, and push to `main`, and GitHub Pages publishes it.

## Structure

```
index.html                       The whole site (single page with anchor sections)
css/styles.css                   All styles (colors and fonts are set at the top)
js/main.js                       Game URL setting and mobile menu toggle
images/team/                     Team photos
images/team/placeholder-avatar.svg  Neutral avatar used until real photos are added
images/team/gameScreenshots/     Screenshots shown in the Game Screenshots section
demo/                            Demo video
docs/                            PDFs and other downloadable documents
.nojekyll                        Tells GitHub Pages to serve files as-is
```

## Previewing locally

Open `index.html` in a browser. All paths are relative, so no server is needed.