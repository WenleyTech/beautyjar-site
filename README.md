# BeautyJar

Static site for Netlify. No build step: publish directory is `.`.

## Before you publish
1. Open a Netlify preview first and send a test through `/apply`, including a photo.
2. In Netlify, open Forms and check that `provider-application` appears. Add an email notification to hello@beautyjar.com.
3. Replace the sample profiles with real ones as people join.

## Adding a provider
Copy `profile-amara-bennett.html`, change the details, remove the "Sample profile: fictional provider" line, the "(example)" note by the license and the `noindex` line, then add the page to `sitemap.xml`.

## Styles and photos
All pages use `assets/beautyjar-77e33f1f.css`. Browsers keep styles and photos for a year, so give any changed file a new name and update the pages that use it.

## Sign-up dates
The form records the date in `joined_on`. Netlify also records when each form arrived.


## Visitor counts
Every page loads Umami (cloud.umami.is), website ID 1810f985-b2f6-46a3-8378-01948e75341f. It only counts on beautyjar.com. Links marked `data-ev` are counted as clicks; on a page named `profile-first-last.html`, clicks are counted for that provider. Finished applications show as visits to `/apply-complete`. Open `/?me` once in a browser to leave your own visits out.
