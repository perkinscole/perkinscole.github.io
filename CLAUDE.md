# Cole Perkins — Personal Professional Website

## Project Overview
A single-page static personal website for Cole Perkins, a middle school CS teacher (Robert Adams Middle School, Holliston MA) with a background in software development (Solutions Architect at Appway). It is for networking, job seeking and showing projects.

## Design
- **Style**: professional, white, simple. One column, system fonts, one link color, thin rules between items. No cards, badges or animation
- **Voice**: direct and plain, like a resume. No poetic or cheesy lines
- **No em-dashes anywhere**. Cole prefers commas or restructured sentences instead
- Only state facts Cole has given or that are on his own sites and repos

## Site Structure
```
index.html              the whole site: intro, Curriculum, Projects, Experience, Contact
style.css               stylesheet
_redirects              redirects from the old pages to sections of index.html, used if the host is Netlify
404.html                the same redirects for hosts that ignore _redirects, such as GitHub Pages
Cole_Perkins_Resume.pdf linked from the intro and Experience
images/web-*.jpg        the four images the page uses (resized, no location data)
images/                 other media from earlier versions, not used on the page
```
The site is live at coleperkins.dev and deploys from the main branch. GitHub Pages deploys this repo too. Which of the two hosts serves the domain (Netlify or GitHub Pages) is unconfirmed.

## Placeholders
Ascend the Ladder and City State are listed under Curriculum projects with "Details coming soon." Their files are in Cole's work account. Do not guess what they are. Search index.html for PLACEHOLDER.

## Key Links
- GitHub: https://github.com/perkinscole
- Care Garden (p5.js sketch): https://editor.p5js.org/RAMS2023Teacher/full/CWu-kavOR
- Rams Care Data Dashboard: https://rams-pbis-data-explorer.streamlit.app/Student_Insights
- Unified Arts Website: https://rams-unified-arts.netlify.app
- Guess That Teacher: has a repo on github.com/perkinscole (couldn't access from previous session due to network restrictions)

## Images in /images/
Already present:
- headshot.jpg — Cole's professional headshot (home page)
- care-garden-group.jpg — Group photo at Care Garden display (portfolio)
- care-garden-install.jpg — Care Garden installation in progress (portfolio)
- care-garden-1.mp4 — GoPro video of installation (**566 MB, needs compression before hosting**)
- care-garden-2.mov — **Was actually VEX content, renamed to vex-demo-2.mov**
- guess-teacher-test.jpg — Students testing Guess That Teacher on classroom TV (student-facing page)
- classroom-robotics.jpg — Students with VEX robots (curriculum)
- classroom-maze.jpg — Robot in wooden maze (curriculum)
- classroom-supplies.jpg — Organized maker shelves (curriculum)
- vex-maze-1.jpg — Modular maze with ramps (curriculum)
- vex-maze-2.jpg — Complex navigation course (curriculum)
- vex-demo.mov — VEX demo video (curriculum)
- vex-demo-2.mov — Second VEX video, was originally misplaced on Care Garden page (curriculum)

## Contact Info (for CV/contact pages)
- Email: cole.perkins@gmail.com
- Phone: (617) 763-6777
- Location: Sherborn, MA
