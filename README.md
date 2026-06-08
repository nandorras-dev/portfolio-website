# Nándor Ras Portfolio

A modern, responsive portfolio website for web designer Nándor Ras. The site uses a minimalist monochrome design, electric-blue accents, smooth interactions, and a persistent dark/light theme.

## Features

- Responsive layout from mobile to large desktop displays
- Sticky navigation with active-section highlighting
- Persistent dark/light mode toggle
- Scroll-triggered reveal animations
- Interactive portfolio project cards
- Mobile navigation menu
- Contact form that opens a prefilled email draft
- Reduced-motion accessibility support

## Built With

- HTML5
- Tailwind CSS via CDN
- Custom CSS
- Vanilla JavaScript
- Google Fonts: Inter

## Project Structure

```text
.
|-- index.html
|-- README.md
|-- assets/
|   |-- css/
|   |   `-- style.css
|   `-- js/
|       `-- main.js
`-- Portfolio/
    |-- albertinaveenstra.nl-Redesign-1920x1080.png
    |-- albertinaveenstra.nl-Redesign-FULL.png
    |-- capsulecrm.com-Redesign-1920x1080.png
    |-- capsulecrm.com-Redesign-FULL.png
    |-- en.blueclue.nl-Redesign-1920x1080.png
    |-- en.blueclue.nl-Redesign-FULL.png
    |-- nandorras.com-1920x1080.png
    `-- nandorras.com-FULL.png
```

## Run Locally

The site can be opened directly through `index.html`, or served locally:

```powershell
python -m http.server 4173 --bind 127.0.0.1
```

Then visit:

```text
http://127.0.0.1:4173
```

An internet connection is required to load Tailwind CSS and the Inter font from their CDNs.

## Portfolio Images

Each project card uses two images from the `Portfolio` directory:

- `*-1920x1080.png`: project card cover
- `*-FULL.png`: full-page design opened when the card is selected

To add another project, place both images in `Portfolio` and add a matching project card inside the `#work` section of `index.html`.

## Customization

- Update page content and project cards in `index.html`.
- Adjust colors, layouts, breakpoints, and animations in `assets/css/style.css`.
- Adjust theme, navigation, reveal, and contact-form behavior in `assets/js/main.js`.
- Replace the placeholder social profile URLs in the footer.
- Change `hello@nandorras.com` in both `index.html` and `assets/js/main.js` to update the contact address.

## Contact Form

The contact form does not require a backend. Submitting it opens the visitor's default email application with a prefilled message addressed to `hello@nandorras.com`.
