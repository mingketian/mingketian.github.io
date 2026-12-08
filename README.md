# Mingke Tian — personal website

Plain HTML and CSS for GitHub Pages. No build step: the files in this folder are the whole site.

Live site: **https://mingketian.github.io/** (GitHub Pages, branch `main`, folder `/ (root)`). Pushing to `main` republishes it in about a minute.

## Pages

| File | Page |
|---|---|
| `index.html` | Home: name, links, photo, introduction, Recent News, What I'm Doing |
| `cv.html` | CV page (embeds `cv.pdf`) |
| `research.html` | Publications and manuscripts |
| `research-*.html` | Detailed page for each paper |
| `education.html` | Education, awards, technical skills |
| `industry.html` | Industrial experience (internships) |
| `projects.html` | Projects |
| `project-dtft.html` | Decision-Targeted Fine-Tuning project page |
| `project-lens-calibration.html` | Training-Free Lens Self-Calibration project page (CS 442 paper PDF at `papers/lens-self-calibration.pdf`) |
| `experience.html` | Redirect to the three pages above (keeps old links working) |
| `project-*.html` | Detailed page for each project |
| `activities.html` | Leadership & Services |
| `trading.html` | Trading Portfolio (data in `assets/pm-data.js`, normalized, no dollar amounts) |

Styles: `assets/style.css`; small behaviors: `assets/site.js`; math: KaTeX in `assets/vendor/`. Every page links the CSS and JS as `...?v=<version>`; after editing either file, change that version string on all pages so browsers fetch the new file.

## Still to add

| Put this file | It appears |
|---|---|
| `papers/magi.pdf` | MAGI paper PDF (its PDF button is still hidden; the other papers link to arXiv, OpenReview, or Drive) |
| `videos/<paper>-pitch.mp4` | The pitch-video slot at the top of each research page (currently commented out) |
