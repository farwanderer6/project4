# SITE 1101 Portfolio

Personal portfolio website for the SITE 1101 (Principles of Information Systems) individual project.

The site is a set of static pages built with HTML, CSS, and JavaScript. There is no build step and no framework. Open `index.html` in a browser to view the site locally.

This repository currently contains the project skeleton only. Pages, layout, and content are added in later commits.

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Home page. Browsers open this file by default. |
| `about.html` | About page. |
| `projects.html` | Projects page. |
| `resume.html` | Optional interactive resume. Left in the project so it can be added later without rearranging the site. |

## Folders

| Path | Purpose |
| --- | --- |
| `css/variables.css` | Theme values: colors, spacing, and fonts. Other stylesheets refer to these names. |
| `css/base.css` | Shared element defaults such as body text, headings, and links. |
| `css/layout.css` | Page shell: navigation bar, footer, and desktop/mobile layout. |
| `css/components.css` | Reusable pieces used on more than one page, such as buttons and cards. |
| `js/main.js` | Behavior shared by every page, starting with the mobile navigation menu. |
| `assets/images/` | Images and icons. Empty until real files are added. |

Each HTML page links the same stylesheets and `js/main.js`. Navigation and footer markup is repeated in each page because a static site has no server to insert a shared fragment. The appearance of those regions is still defined once, in `css/layout.css`.

## Design notes

The visual theme is a dark grey and black background. Those colors will be set in `css/variables.css` when the shared layout is built. The layout must work on desktop and mobile screens.

## GitHub

Version control is local for now. A GitHub remote is not configured yet. The navigation bar will link to the GitHub repository once that URL exists.
