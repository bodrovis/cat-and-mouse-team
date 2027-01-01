# Cat & Mouse Translation Team

The official website of [Cat & Mouse](https://catandmouseteam.xyz/), an independent team of translators and writers working on video game localization, literary translations, original fiction, game guides, and historical research.

## Tech stack

- [Hugo](https://gohugo.io/) — static site generator
- [Tailwind CSS](https://tailwindcss.com/) — styling
- [Firebase Hosting](https://firebase.google.com/products/hosting) — deployment

## Local development

Make sure Hugo, Node.js, and npm are installed.

Install dependencies and start the development server.

```sh
npm ci
npm run dev
```

Open [localhost:1313](http://localhost:1313/) in your browser.

## Building

Run the following command to generate the site in the `public/` directory.

```sh
npm run build
```

## Deployment

With the Firebase CLI installed and authenticated, run the following command to build and deploy the site.

```sh
npm run deploy
```

## Copyright

All original content, translations, and research materials are protected by copyright unless otherwise stated. Reproduction and redistribution require prior permission from the Cat & Mouse team, except as permitted by applicable law.
