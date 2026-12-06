# Engineering Portfolio

A React + Vite portfolio presenting systems engineering case studies, technical domains, and selected academic/experimental projects.

## Local development

- Install dependencies: `npm ci`
- Start development server: `npm run dev`
- Production build: `npm run build`
- Preview build: `npm run preview`

## Content and configuration

Project/profile data is maintained in `src/data.js`. Before public deployment, verify all project descriptions, implementation statuses, education details, contact channels, and evidence claims. Do not publish placeholder contact information or claim a downloadable resume unless a real file is linked.

## Current portfolio corrections

- Project Genesis links to the actual `Project-Genesis` repository.
- NetSage links to the actual `NetAI-Sage` repository.
- Placeholder email and generic LinkedIn links have been removed from the data record.
- The nonfunctional resume-download anchor now links to the GitHub repository profile.

## Deployment

This is a static frontend. Build with Vite and deploy the generated `dist/` directory to a compatible static host. Review the hosting configuration in `wrangler.jsonc` before publishing.
