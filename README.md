<h1 align="center">Adriana Oliveira Fotografias</h1>
<h3 align="center">Landing page and portfolio site for a photographer</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Astro-BC52EE?style=for-the-badge&logo=astro&logoColor=white" alt="Astro" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Sanity-F36458?style=for-the-badge&logo=sanity&logoColor=white" alt="Sanity" />
</p>

A landing page that presents the portfolio and services of the photographer Adriana Oliveira.

<img src="public/homepage.png" alt="Home page" />
<img src="public/servicepage.png" alt="Services page" />
<img src="public/gallery.png" alt="Gallery" />

## How it works

![Astro renders pages with content from Sanity; contact forms go to FormSubmit.co](.github/assets/architecture.svg)

Built with Astro 5 (server rendering) and React islands, content in Sanity, forms through FormSubmit.co, deployed with the Vercel adapter.

## Running locally

Create a `.env` file with `VITE_PROJECT_ID` and `VITE_DATASET` (your Sanity project), then:

```bash
npm install
npm run dev
```

`npm run build` and `npm run preview` produce and serve the production build.
