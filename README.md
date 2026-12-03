# CLASSS Projects — static launch website

A custom React engineering-project catalogue with an original CLASSS logo, a light charcoal/red design and direct WhatsApp enquiries.

## Local build

```sh
npm ci
npm run build
python3 -m http.server 8000 --directory dist
```

Open http://localhost:8000. Node.js 24 is configured for deployment.

## Vercel

Import `ambareesh1/classsprojects`, keep the repository root, Framework Preset **Other**, Install Command `npm ci`, Build Command `npm run build` and Output Directory `dist`. `vercel.json` includes these settings. No environment variables or database are required.

## WhatsApp-first launch

There are no contact forms, submission endpoints, accounts, checkout or Google Sheets submission integrations in this release. All project, kit, service and institutional enquiry actions open a prefilled WhatsApp conversation with **+91 98451 67856**. A visitor chooses when to send the message. Search and project filters operate in the browser.

Edit the `wa()` helper in `src/main.jsx` to change the business contact number. Keep the international number digits only in the WhatsApp URL.

## Content and design

- React source: `src/main.jsx`, with an accessible project detail dialog and catalogue filters.
- Stylesheet source: `src/styles.css`; the build copies it to `dist/style.css`.
- HTML/metadata: `index.template.html`.
- Original generated logo: `dist/assets/classs-logo-v2.png` (transparent PNG).
- Favicon: `dist/assets/favicon.svg`.
- Real representative board photography: `dist/assets/` and `dist/image-credits.html`.

This is an original static layout, not a purchased WordPress theme. Projects are clearly labelled as illustrative concepts. Final specifications, pricing, stock and delivery are discussed before a quote. Replace representative photographs with actual CLASSS builds as they become available.

The logo was created with the built-in image-generation tool using this brief: an original horizontal CLASSS PROJECTS wordmark, charcoal lettering, an engineering-red segmented C with subtle circuit nodes, transparent background and no slogan. It is a raster PNG; editable vector artwork is not included.

## Assets and build

The ESP32 photo is stored in numbered Base64 source parts for upload compatibility. The build restores it to `dist/assets/esp32.jpg`. Keep all parts in `assets-source/`.

No credentials, customer data or third-party theme files are needed for this launch. WordPress/WooCommerce can be implemented separately when live commerce and content administration are required.
