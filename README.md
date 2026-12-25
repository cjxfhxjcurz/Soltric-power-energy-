# Soltric Power Energy website

## Run locally
1. Install Node.js (LTS) from nodejs.org
2. In this folder: `npm install`
3. `npm run dev`, then open the address shown (usually http://localhost:5173)

## Deploy
`npm run build` creates `dist/`. Upload it to Netlify, Vercel or any static host.

## Before going live
- `src/config.js`: replace social links and sample photos (put your own in `public/`, use paths like `/roof.jpg`).
- Check every photo loads and suits its caption.
- Confirm the service descriptions in `src/components/Sections.jsx`.
- The form opens WhatsApp with the details filled in; nothing is stored on a server.

## Structure
    index.html            SEO metadata, fonts
    src/App.jsx           page layout
    src/config.js         contacts, links, images
    src/components/       Navbar, Hero, Sections, Contact, Footer
