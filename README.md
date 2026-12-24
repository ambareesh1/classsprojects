# CLASSS Robotics & Automation — static launch website

A static React services and engineering-project website for CLASSS Robotics & Automation, with a navy/teal design and direct WhatsApp enquiries.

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

There are no contact forms, submission endpoints, accounts, checkout or Google Sheets submission integrations in this release. All project, kit, service and institutional enquiry actions open a prefilled WhatsApp conversation with **+91 94805 51221**. A visitor chooses when to send the message. Search and project filters operate in the browser.

Edit the `wa()` helper in `src/main.jsx` to change the business contact number. Keep the international number digits only in the WhatsApp URL.

## Content and design

- React source: `src/main.jsx`, with an accessible project detail dialog and catalogue filters.
- Stylesheet source: `src/styles.css`; the build copies it to `dist/style.css`.
- HTML/metadata: `index.template.html`.
- Website brand lockup: `dist/assets/classs-robotics-logo.svg` (navy/teal SVG).
- Favicon: `dist/assets/favicon.svg`.
- Real representative board photography: `dist/assets/` and `dist/image-credits.html`.

This is an original static layout, not a purchased WordPress theme. Projects are clearly labelled as illustrative concepts. Final specifications, pricing, stock and delivery are discussed before a quote. Replace representative photographs with actual CLASSS builds as they become available.

The website uses a text-based navy/teal brand lockup with the CLASSS Robotics & Automation business name. The printed business card is the reference for the service list and contact details.

## Assets and build

The ESP32 photo is stored in numbered Base64 source parts for upload compatibility. The build restores it to `dist/assets/esp32.jpg`. Keep all parts in `assets-source/`.

No credentials, customer data or third-party theme files are needed for this launch. WordPress/WooCommerce can be implemented separately when live commerce and content administration are required.


## Business card service update

The site lists prototype development, website development, mobile app development, IoT & AI solutions, robotics & automation, robotics kits & components, mechanical CAD design & engineering analysis, and 3D printing.

Contact: +91 94805 51221, info@classsrobotics.in. Address: 140, 2nd Floor, SP Road, Bengaluru – 560002. GSTIN: 29AANCC6469R1ZF. The site remains at https://classsprojects.in/ and all service enquiries use WhatsApp.

The text-based navy/teal brand lockup is `dist/assets/classs-robotics-logo.svg`. Source photos are representative hardware photos, not claims of completed client work.
