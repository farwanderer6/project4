# SITE 1101 Portfolio

Personal portfolio website for the SITE 1101 (Principles of Information Systems) individual project.

The site is a set of static pages built with HTML, CSS, and JavaScript. There is no build step and no framework. Open `index.html` in a browser to view the site locally.

The home page has a profile photo, a short course-project introduction, and links to About, Projects, and Resume. The About page contains the provided background and course qualification, with a link to the certificate. The Projects page contains image cards and short descriptions for Project 1, Hour of Code, and Robotics. The Resume page is still empty.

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
| `assets/images/` | The profile photo and three project photos supplied for the portfolio. |
| `assets/certificates/` | Course certificates linked from the About page. |

Each HTML page links the same stylesheets and `js/main.js`. Navigation and footer markup is repeated in each page because a static site has no server to insert a shared fragment. The appearance of those regions is still defined once, in `css/layout.css`.

## Design notes

The page background is dark grey (`#1c1c1c`). The header and footer are black. Both values live in `css/variables.css`. On narrow screens the page links sit behind a Menu button. From 48rem (768px) upward they sit in a horizontal bar.

## GitHub

The footer link currently points at `https://github.com/`. That is a placeholder until the real repository URL is available. Version control is still local only; this project does not have a GitHub remote yet.
