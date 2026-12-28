# BeautyJar

Static site for Netlify. No build step: publish directory is `.`.

## Before you publish
1. Open a Netlify preview first and send a test through `/apply`, including a photo.
2. In Netlify, open Forms and check that `provider-application` appears. Add an email notification to hello@beautyjar.com.
3. Replace the sample profiles with real ones as people join.

## Adding a provider
Copy `profile-amara-bennett.html`, change the details, remove the black "Sample profile: fictional provider" bar, the "(example)" note by the license and the `noindex` line, then add the page to `sitemap.xml`.

## Styles
All pages use `assets/beautyjar-5.css`. Browsers keep it for a year, so if you change it, rename it (for example `beautyjar-6.css`) and update the pages.

## Sign-up dates
The form records the date in `joined_on`. Netlify also records when each form arrived.
