<h1 align="center">Umbrella Corporation Fictional Site</h1>

<p align="center">
  A fictional corporate website inspired by the <em>Resident Evil</em> universe.
</p>
<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript" />
</p>

<p align="center">
<img src="https://img.shields.io/badge/license-MIT-blue" alt="License" />
</p>

> Practical Assignment 1 for the Client-Side Web Programming course unit of the Software Development CTeSP at ISTEC Porto (academic year 2025/2026).  
> Developed as a group project.  
> Completed in April 2026.  
> Unofficial, non-commercial fan work, not affiliated with Capcom (see [Disclaimer](#disclaimer)).

**Live site:** https://sofiaateixeiraa.github.io/umbrella-corporation-site/

## Screenshots

<table align="center">
   <tr>
      <td align="center"><img src="docs/screenshots/index.png" width="300px" alt="Home page" /></td>
      <td align="center"><img src="docs/screenshots/sobre.png" width="300px" alt="About Page" /></td>
   </tr>
   <tr>
      <td align="center"><sub>Home</sub></td>
      <td align="center"><sub>About</sub></td>
   </tr>
</table>

<table align="center">
   <tr>
      <td align="center"><img src="docs/screenshots/equipa.png" width="300px" alt="Team Page" /></td>
      <td align="center"><img src="docs/screenshots/projetos.png" width="300px" alt="Projects Page" /></td>
      <td align="center"><img src="docs/screenshots/contacto.png" width="300px" alt="Contact Page" /></td>
   </tr>
   <tr>
      <td align="center"><sub>Team</sub></td>
      <td align="center"><sub>Projects</sub></td>
      <td align="center"><sub>Contact</sub></td>
   </tr>
</table>

## Features

- **Company overview:** institutional information, company mission, and statistics.
- **Team:** employee information, leadership cards, access levels, and operational divisions.
- **Research projects:** project cards with status badges, authorization levels, and external links.
- **Contact form:** HTML form controls with built-in and JavaScript validation.
- **Navigation:** consistent navigation across five pages, with an indicator for the active page.

## Pages

| Page            | Description                                                                    |
| --------------- | ------------------------------------------------------------------------------ |
| `index.html`    | Home page with company statistics, divisions, and a recruitment call to action |
| `sobre.html`    | Company identity, mission, and values                                          |
| `equipa.html`   | Leadership, employees, access levels, and operational divisions                |
| `projetos.html` | Research programmes, project statuses, and authorization levels                |
| `contacto.html` | Contact form with validation                                                   |

## Tech stack

| Area            | Technology                                                                         |
| --------------- | ---------------------------------------------------------------------------------- |
| Structure       | HTML5                                                                              |
| Styling         | CSS3                                                                               |
| Form validation | JavaScript                                                                         |
| Fonts           | [Google Fonts](https://fonts.google.com/): Orbitron, Share Tech Mono, and Rajdhani |

## Project structure

```text
umbrella-corp/
├── index.html       # Home page
├── sobre.html       # Company overview
├── equipa.html      # Team and organization
├── projetos.html    # Research programmes
├── contacto.html    # Contact form
├── contacto.js      # Contact form validation
├── style.css        # Shared stylesheet
├── images/          # Website images
└── docs/
    └── screenshots/ # README screenshots
```

## Getting started

### Live site

The site is published with GitHub Pages: https://sofiaateixeiraa.github.io/Umbrella-Corporation-Site/

### Run locally

#### Prerequisites

- A modern web browser

#### Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/sofiaateixeiraa/Umbrella-Corporation-Site.git
   cd Umbrella-Corporation-Site
   ```

2. Open `index.html` in your browser.

## Team

- [Sofia Teixeira](https://github.com/sofiaateixeiraa): Team and Projects pages (`equipa.html`, `projetos.html`)
- [Gonçalo Pereira](https://github.com/Yatate): About and Contact pages (`sobre.html`, `contacto.html`)
- Both: Home page and shared stylesheet (`index.html`, `style.css`)

## Acknowledgements

- [Google Fonts](https://fonts.google.com/) for the Orbitron, Share Tech Mono, and Rajdhani typefaces.
- [Resident Evil Wiki](https://residentevil.fandom.com/wiki/Resident_Evil_Wiki) for external project references and some of the images in `images/`.
- [Unsplash](https://unsplash.com/) for photographs in `images/`, used under the [Unsplash License](https://unsplash.com/license).
- [Flaticon](https://www.flaticon.com/) for icons in `images/`, used under the [Flaticon license](https://www.flaticon.com/legal), with attribution to the respective authors.

## License

The source code of this project (HTML, CSS, and JavaScript) is released under the [MIT License](LICENSE).

The MIT License does not cover the _Resident Evil_ and Umbrella Corporation names, logos, and imagery, which belong to Capcom Co., Ltd., or any other third-party assets (images, icons, fonts), which belong to their respective owners and are subject to their own licenses.

## Disclaimer

_Resident Evil_, Umbrella Corporation, and related names, logos, and imagery are trademarks and/or copyrighted works of Capcom Co., Ltd. This project is an unofficial, non-commercial fan work made for educational purposes only. It is not affiliated with, sponsored by, or endorsed by Capcom.
