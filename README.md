# Kynetiq — Managed Remote Operations

Website for **Kynetiq**, a Lagos-based managed remote operations agency. Kynetiq recruits, trains and supervises remote operators who handle customer service, onboarding and retention, admin, outreach, education operations, freelancer management and reporting for growing businesses.

## What's in this folder

| File | Purpose |
|---|---|
| `index.html` | The whole website: markup, styles and scripts in one file |
| `favicon.svg` | Browser tab icon |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

The site needs no build step and no dependencies. Fonts load from Google Fonts.

## Features

- Hero section with an animated "ops console"
- Seven clickable service departments
- Four-step deployment process
- Pricing with a monthly / quarterly toggle
- Freelancer "Join the network" section
- FAQ accordion
- Contact form with an on-page confirmation (front-end only; see below)

## Run it locally

Open `index.html` in any browser.

## Publish with GitHub Pages

1. Push these files to the root of a GitHub repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Before going live

These details are placeholders. Replace them in `index.html`:

- Email `hello@kynetiq.ng` and phone / WhatsApp `+234 901 555 0147`
- Office address, company registration number (`RC 0000000`) and social media links
- Prices (₦250,000 Spark Pod, ₦650,000 Flux Pod) and promised timelines
- The founder's surname, if you want it shown

The contact form shows a confirmation but doesn't send messages anywhere yet. To receive the messages, connect it to a form service such as Formspree or Getform. You do this by giving the `<form>` an `action` URL and removing the `submit` handler's `preventDefault`.
