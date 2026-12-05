# SAMO Habaneros website

A static website for SAMO, a habanero farm in Egypt ("Premium Habaneros, Born Hot"). It's plain HTML, CSS and JavaScript, with no build step and no backend.

## Files

```
index.html        the whole site (English + Arabic, styles and scripts inline)
logo.png          SAMO logo
favicon.png       browser tab icon
img/              pepper cut-outs from SAMO's own photos (transparent PNG, shadow built in)
README.md         this file
```

Fonts load from Google Fonts. Everything else is in this folder.

## Put it on GitHub

1. On github.com, click **New repository**, name it (for example `samo-website`) and click **Create repository**.
2. On the new repo's page, click **uploading an existing file**, then drag in everything from this folder, including the `img` folder. Click **Commit changes**.

## Publish with Cloudflare Pages

1. In the Cloudflare dashboard, go to **Workers & Pages → Create → Pages → Connect to Git**, and pick the repo.
2. Build settings: Framework preset **None**, build command **empty**, build output directory **/** (the repo root).
3. Click **Save and Deploy**. The site goes live at `https://<project>.pages.dev`. You can add a custom domain under **Custom domains**.

Every new commit to the repo redeploys the site automatically.

## Enquiry form: one-time activation

The enquiry form sends every submission to **samohabanero@gmail.com** through FormSubmit (formsubmit.co), a free service with no account needed.

1. Once the site is live, fill in the form once yourself and press **Send enquiry**.
2. FormSubmit emails samohabanero@gmail.com an **"Activate Form"** link. Check spam if it isn't in the inbox. Open the email and click the link.
3. That's it. From then on, every enquiry arrives in that inbox as an email. Its subject reads "New SAMO enquiry from …", and pressing Reply answers the customer directly.

Optional: FormSubmit's activation email also gives a random alias string. To keep the address out of the page source, replace `samohabanero@gmail.com` in this line of `index.html` with that alias:

```js
const TO='samohabanero@gmail.com';
```

If sending ever fails, the form shows the visitor their message with a Copy button and an email link to samohabanero@gmail.com, so no enquiry is lost.

## Other contact links

The "Prefer email?" link and the footer link both open an email to samohabanero@gmail.com. Instagram links go to https://www.instagram.com/samohabaneros/.

## Language

The عربي / English button switches the whole site, with a right-to-left layout for Arabic. The choice is remembered on that device. Adding `#ar` to the address opens the site in Arabic.
