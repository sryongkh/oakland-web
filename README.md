# Oakland Energy Consulting

A responsive website for Oakland Energy Consulting, built from an existing design. The pages are PHP templates with HTML, CSS and JavaScript, published as static files on GitHub Pages.

**[View the live site](https://sryongkh.github.io/oakland-web/)**

![Oakland home page: the headline "Redefining Energy" beside a photo of a street light](docs/home.webp)

![Oakland Portfolio page, with a photo of an electric car charging](docs/portfolio.webp)

## What is in the project

- Home, About, Services, Portfolio, project detail, Contact and Privacy pages.
- Page transitions with Barba.js and GSAP: a panel covers the old page, then reveals the new one. The code is in `assets/js/theme.js`.
- Layouts for phones, tablets and desktops in `assets/css/responsive.css`.
- A shared `header.php` and `footer.php`, included by every page.

## Run locally

You need PHP. From the project folder:

```sh
php -S localhost:8000
```

Then open [localhost:8000](http://localhost:8000). GSAP and Barba.js load from a CDN, so page transitions need an internet connection.

## Publishing

A push to `main` runs `.github/workflows/pages.yml`. It renders each PHP template to HTML, changes the `.php` links to `.html`, and publishes the result to GitHub Pages.

## Scope

This is the front end only. The Contact page has no backend, so its form does not send messages.
