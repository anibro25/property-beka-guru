PROPERTY BEKA GURU - hostable prototype
=======================================

This folder is a complete website. It needs no install and no build step.

1. Live site: https://anibro25.github.io/property-beka-guru/ (GitHub Pages)
   To host elsewhere instead:
   - Go to https://app.netlify.com/drop
   - Drag this whole folder (property-beka-guru-site) onto the page.
   - Netlify gives you a public https link. Sign up (free) to keep the site
     and to rename the link, for example property-beka-guru.netlify.app

2. Install it on an Android phone (no APK needed)
   - Open your new link in Chrome on the phone.
   - Menu (three dots) > "Add to Home screen" / "Install app".
   - It opens full screen with its own icon, like a normal app.

3. Get a real .apk file
   - Go to https://www.pwabuilder.com and paste your Netlify link.
   - Choose "Package for stores" > Android > Generate.
   - Download the zip. It contains a signed .apk you can install on a phone
     (allow "install unknown apps" for your file manager), plus an .aab for
     the Google Play Store and a signing key. Keep that key safe: you need
     the same key for every future update.
   - Optional: upload the assetlinks.json from the zip to
     .well-known/assetlinks.json in this folder and redeploy, so the app
     opens without a browser address bar.

Notes
- Data (accounts, listings, enquiries) is saved only in each phone's or
  browser's own storage in this prototype. Two people do not see each
  other's posts yet; that needs the real backend (Supabase).
- The map is a stylised prototype map, not Google Maps.
