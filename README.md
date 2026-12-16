# ORBIT ATLAS — Beyond the Known

A responsive, frontend-only space exploration experience built for the RALA PRIME PVT LTD Full Stack Web Development Intern practical assessment (Round 2, 17 December 2026).

## Highlights
- Immersive cinematic hero with animated starfield canvas
- Editorial visual system: dark observatory palette, acid-lime accents, Manrope + DM Mono typography
- Interactive planet explorer with category filters and planet detail modals
- Human spaceflight timeline with mission milestones
- Overview Effect feature section and interactive cosmic knowledge check
- Responsive layouts for mobile, tablet and desktop
- Motion transitions, hover states, accessible labels and reduced-motion support
- No backend, database, API key or environment variables required

## Tech stack
React, Vite, CSS, Framer Motion, Lucide React.

## Run locally
```bash
npm install
npm run dev
```

## Production build
```bash
npm run build
npm run preview
```

## Deploy to Vercel
1. Push this folder to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import the repository.
3. Framework preset: **Vite**. Build command: `npm run build`. Output directory: `dist`.
4. Deploy. No environment variables are needed.

## Notes
Planet photography uses remote Unsplash image URLs; an internet connection is required for those images and Google Fonts. All application functionality is frontend-only as requested.

## Deploy to GitHub Pages

This repository includes a GitHub Actions workflow at `.github/workflows/deploy.yml`.
After pushing the project to the `main` branch:

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, select **GitHub Actions** as the source.
3. Open the **Actions** tab and wait for the **Deploy Orbit Atlas to GitHub Pages** workflow to complete.
4. Your site will be published at: https://thepranav7.github.io/orbit-atlas/

The Vite base path is configured for the `/orbit-atlas/` repository URL.
