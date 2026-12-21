# Portfolio · Tailwind CSS

A single-page personal portfolio built with plain HTML and **Tailwind CSS 3**, with a dark-mode toggle and a mobile hamburger menu.

## Sections

Home · About · Portfolio · Clients · Blog · Contact

## Features

- Responsive layout from mobile to desktop
- Dark mode toggle (class strategy)
- Hamburger navigation on small screens
- Contact form layout and social links

## Tech

HTML · Tailwind CSS 3 · vanilla JavaScript (`dist/js/script.js`)

## Run locally

```bash
git clone https://github.com/Rizky28eka/Portofolio_tailwind_CSS.git
cd Portofolio_tailwind_CSS
npm install
npx tailwindcss -i ./src/input.css -o ./dist/output.css --watch
```

Then open `index.html` in your browser.

## Structure

```
index.html          page markup
src/input.css       Tailwind entry
dist/output.css     compiled CSS
dist/js/script.js   menu and dark-mode logic
dist/img/           images
```

## Author

Made by **Rizky Eka Haryadi** · [heyeka.io](https://heyeka.io) · [GitHub](https://github.com/Rizky28eka)

If this helped you, a ⭐ on the repo is appreciated.
