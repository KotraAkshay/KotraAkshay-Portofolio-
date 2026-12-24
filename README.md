# Kotra Akshay — Professional Portfolio

A responsive React + Vite portfolio website built from the information in the supplied resume.

## Run locally

1. Install Node.js (LTS).
2. Extract this project folder.
3. Open a terminal in the project folder.
4. Run:

```bash
npm install
npm run dev
```

5. Open the local URL printed by Vite (usually http://localhost:5173).

## Build for deployment

```bash
npm run build
npm run preview
```

The production site is generated in `dist/`.

## Deploy

- **Vercel:** Import the project repository. Framework preset: Vite. Build command: `npm run build`. Output directory: `dist`.
- **Netlify:** Import the project repository. Build command: `npm run build`. Publish directory: `dist`.

No environment variables are required for the current version.

## Contact form behavior

The contact form validates required fields and opens the visitor's default email application using a `mailto:` link. It does not send messages directly from the website. For server-side delivery, connect a service such as Formspree or a custom backend before publishing.

## Resume

The original uploaded resume is included at `public/Kotra_Akshay_SE.pdf` and is linked from the navigation and hero section.

## Before publishing

- Confirm that the dates and designation in the experience section are still accurate.
- The supplied professional headshot is installed at `public/profile.webp` and displayed in the homepage profile card.
- Add direct repository/demo links to individual projects if you want them displayed. The resume only provides a GitHub Pages publication statement, not individual project URLs.
- Consider whether you want your phone number publicly visible.
