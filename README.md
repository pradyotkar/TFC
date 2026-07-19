# Pradyot Kar Website Clone

Static profile website based on the public content and structure of [pradykar.com](https://pradykar.com/). The site presents Pradyot Kar's enterprise AI, payments, compliance automation, reliability, and labs profile in a maintainable file structure.

## File Structure

```text
pradykar-profile/
+-- index.html                 # Home page with hero, metrics, expertise, experience, work, labs, and CTA
+-- css/
|   +-- styles.css             # Shared responsive styling, dark theme, cards, timelines, and forms
+-- js/
|   +-- main.js                # Mobile navigation, active nav state, reveal animations, form prototype
+-- images/
|   +-- brand-mark.svg         # Self-contained SVG brand mark
+-- pages/
|   +-- expertise.html         # Expanded expertise profile
|   +-- experience.html        # Career timeline and leadership details
|   +-- work.html              # Selected work and engagement themes
|   +-- labs.html              # Daily AI Digest and MarketPulse lab profiles
|   +-- contact.html           # Static project intake/contact page
+-- README.md                  # Project documentation
```

## What Was Analyzed

The live site content identifies Pradyot Kar as an enterprise AI and payment infrastructure leader, former Visa Senior Director, and CEO (US) of Bayshore Intelligence Solutions. Key sections represented in this clone:

- Enterprise AI and agentic systems
- Payment infrastructure and high-scale authorization platforms
- Compliance automation, KYC/AML, SOX, PCI DSS, and FFIEC context
- Reliability and operational readiness
- Startup advisory and AI product architecture
- Daily AI Digest and MarketPulse experiments
- Contact / project discussion CTA

## Preview Locally

Open `index.html` directly in a browser, or serve the folder with any static server:

```bash
python3 -m http.server 8080
```

Then visit:

```text
http://localhost:8080
```

## Customization Notes

- Update page copy directly in the HTML files.
- Adjust colors, layout, and responsive behavior in `css/styles.css`.
- Replace `images/brand-mark.svg` with a production logo if one is available.
- The contact form is a front-end prototype. Connect it to a CRM, Formspree, Netlify Forms, EmailJS, or a custom backend before production use.
- External links currently point to LinkedIn and Bayshore Intelligence Solutions.

## Technical Stack

- HTML5
- CSS3 custom properties
- Vanilla JavaScript
- Google Fonts: Inter and JetBrains Mono

## Deployment

This site can be deployed to any static host, including GitHub Pages, Netlify, Vercel, Cloudflare Pages, or a basic web server. Preserve the folder structure so relative links and shared assets resolve correctly.
