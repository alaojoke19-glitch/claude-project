# GrowthDesk — From first contact to lasting growth

Website for **GrowthDesk**, which helps AI, blockchain and technology teams find potential clients and support them after the sale. It is headquartered in Abuja and works with clients worldwide.

The site follows the GrowthDesk Brand Kit (Edition 01):
- **Colours:** Ink, Electric, Ivory, Midnight, Mist and Sky.
- **Gradients:** Pulse and Daybreak, at 135°.
- **Typefaces:** DM Sans and DM Mono.
- **Logos:** the official ones in `assets/`.

## What's in this repository

| Path | Purpose |
|---|---|
| `index.html` | The whole website: markup, styles and scripts in one file |
| `assets/` | Brand files: logos, icons, `brand.css` and the social sharing image |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
| `design/GrowthDesk.dc.html` | The source design from Claude Design, for reference |

The site needs no build step and no dependencies. DM Sans and DM Mono load from Google Fonts.

## Features

- **Hero section:** a "today at GrowthDesk" panel showing both links, outreach and client support.
- **"One relationship, two links":** explains how the two links work together.
- **Services:** seven services, each with its own detail panel.
- **Pricing:** a currency switcher (USD, GBP, EUR, CAD, AED, NGN) and a monthly/quarterly switch.
- **Supporting sections:** how it works, a founder's note, careers and an FAQ.
- **Contact form:** shows an on-page confirmation, but is front-end only (see below).

## Run it locally

Open `index.html` in any browser.

## Publish with GitHub Pages

1. Make the repository public in **Settings → General**, or use a paid plan.
2. Go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.
3. The site appears at `https://<username>.github.io/<repo-name>/`.

## Before going live

These details are samples. Replace them in `index.html`:

- **Contact details:** `hello@growthdesk.io`, `+234 902 555 0147` and the Abuja address.
- **Plan prices:** in the `CUR` table inside the script, per currency.
- **Social links (LinkedIn and X), founder's surname and promised response times.**

The contact form shows a confirmation but doesn't send messages anywhere yet. To receive the messages, connect it to a form service such as Formspree. You do this by giving the `<form>` an `action` URL and removing `preventDefault` from the submit handler.
