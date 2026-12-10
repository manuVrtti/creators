# Creators Enterprise — Website

Marketing site for Creators Enterprise, a full-stack staffing and placement partner
operating across the US and India, with domain focus in Healthcare and Insurance.

## Stack

A single self-contained `index.html`. No build step, no dependencies to install.
Open the file in a browser, or serve the folder:

```bash
npx serve .
```

External requests are limited to the Inter webfont (Google Fonts) and client logo
marks (Simple Icons CDN). Logo marks fail gracefully to text if the CDN is
unreachable.

## Structure

| Section      | Notes                                                        |
| ------------ | ------------------------------------------------------------ |
| Hero         | Two-column: copy + an illustrative shortlist/vetting mock     |
| Stats        | Count-up figures, animated on scroll into view                |
| About        | Three positioning cards                                       |
| Services     | Service cards + the five-stage hiring process                 |
| Technologies | Tech coverage grid + Databricks hiring practice banner        |
| Product      | Klymb.ai, our learning platform, with three offerings + link  |
| Partners     | Continuous marquee of current partners, pauses on hover       |
| Testimonials | Three quote cards                                             |
| Contact      | Sales form (currently a `mailto:` handler) + company details  |

All motion respects `prefers-reduced-motion`.

## Planned work

- Port to React (components are already delineated section by section)
- Replace the `mailto:` form handler with a real form endpoint
- Add a mobile navigation menu (links are currently hidden below 860px)
- Add partner logos (names only for now: NextGen Identity, DAStek Softwares, Digikraft 360, Multisoft Systems)
