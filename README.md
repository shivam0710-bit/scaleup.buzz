# Luxury 3D Digital Agency Website

A separate Astro starter for a premium white-luxury digital agency offering:
- Web development
- App development
- Meta Ads management

## Requirements
- Node.js 20.3+ (recommended)
- npm

## Run locally
```bash
npm install
npm run dev
```
Open the local URL shown by Astro (usually http://localhost:4321).

## Production build
```bash
npm run build
npm run preview
```

## Before publishing
1. Replace `YOUR BRAND` / `YourBrand` with the final agency name.
2. Replace `hello@example.com` and the WhatsApp number in `src/components/Header.astro`, `Footer.astro`, and `ContactForm.astro`.
3. Update `site` in `astro.config.mjs` to your real domain.
4. Replace illustrative portfolio projects and sample testimonials with genuine work only.
5. Add your real privacy policy, terms, and contact details.
6. Connect the contact form to a form backend or serverless endpoint. The current form opens the visitor's email app using a `mailto:` link; it does not store submissions.
7. Add Google Analytics and Search Console after the domain is live and consent/privacy requirements are addressed.

The 3D hero uses Three.js and GSAP. It includes a reduced-motion fallback and a static CSS fallback if WebGL is unavailable.
