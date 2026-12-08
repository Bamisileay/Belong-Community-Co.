# Belong Community Co. website

A single-page static site. Everything (images, styles, scripts) is inside `index.html`, so there is no build step.

## Before you go live
Open `index.html` and edit the two settings near the bottom, in the `<script>`:
- `BUSINESS_EMAIL` - your business email (used for the envelope icon and as a fallback for the form).
- `FORM_ENDPOINT` - a Formspree URL (create a free form at formspree.io, copy its URL) so inquiries are emailed to you automatically.
Also replace the `href="#"` on the social icons with your profile links.

## Deploy on Vercel (easiest)
1. Push this folder to a GitHub repository (or use `npx vercel` in this folder).
2. On vercel.com choose Add New > Project, import the repository.
3. Framework Preset: Other. Leave build command and output directory empty. Deploy.

## Deploy on GitHub Pages
1. Create a repository and upload `index.html` and `README.md` to the main branch.
2. Repository Settings > Pages > Deploy from a branch > main / (root) > Save.
3. Your site appears at https://YOUR-USERNAME.github.io/REPOSITORY-NAME/
