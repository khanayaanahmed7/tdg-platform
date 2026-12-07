# TDG Website (React + Vite)

Eight responsive routes: Home, About TDG, Opportunities, Our Vision, Our Community, Leadership, Gallery and Contact.

## Run
- Install Node.js LTS.
- Run `npm install`
- Run `npm run dev`
- Production build: `npm run build` (output: `dist`).

## Vercel
Import the GitHub repository into Vercel. Select Vite, build command `npm run build`, output directory `dist`. `vercel.json` handles React Router routes.

## Before launch
1. Replace the temporary text TDG mark in `src/components.jsx` with the supplied official logo asset.
2. Replace remote Unsplash sample photos in page files with TDG-approved photographs and confirm image permissions.
3. Add the final Google Form URL to `FORM_URL` in `src/pages/Contact.jsx`.
4. Add verified social links, official email and public contact number only after they are confirmed.
5. Confirm establishment year 2024 before making any public claim.
6. Add approved biographies and photographs for additional core team members.

The first release is static. No backend, database, login or custom enquiry storage is included. Opportunity content is deliberately free of guaranteed income or outcome claims. The supplied PDF identifies the logo as received, but this archive uses a temporary text mark because the original logo file was not available as a separate asset in the current source package.
