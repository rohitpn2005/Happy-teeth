HAPPY TEETH DENTAL CLINIC - WEBSITE
====================================

THE WHOLE SITE IS ONE FILE: index.html
The logo, clinic video and Dr. Juliet's photo are all built INTO index.html,
so it works on its own. Double click it and everything shows.

WHAT'S NEW IN THIS VERSION
- Your logo (background removed, transparent) is now in the top bar, the
  footer and the browser tab icon. The clean transparent files are also in
  the "logo" folder if you need them elsewhere (print, social, etc).
- Reviews section now shows a Google rating summary with a "Write a review"
  button and a "See all on Google" button.
- The map now pins the actual clinic, with a "Get directions" button.

PUBLISH IT (free)
- Easiest: go to https://app.netlify.com/drop and drag index.html in.
- Or upload index.html to any web host / cPanel. Static, no build step.

SHOWING LIVE GOOGLE REVIEWS (optional)
Right now the site shows curated patient reviews plus the live rating summary,
and the buttons send people to your real Google listing. To pull your actual
Google review text in automatically:
  1. In Google Cloud, create a project and enable "Places API". Make an API key.
  2. Get your clinic's Place ID from:
     https://developers.google.com/maps/documentation/places/web-service/place-id
  3. Open index.html in a text editor, find these two lines near the reviews
     script and paste your values:
         const GOOGLE_PLACES_API_KEY="";
         const GOOGLE_PLACE_ID="";
  4. Save. The site will then load your live Google rating and reviews.
  Note: Google's API only returns up to 5 reviews (their limit), which is why
  the "See all on Google" button always links to your full review list.
Adding a review: the "Write a review" button opens your Google review form.
Those reviews then appear on Google (and in the site once the API is on).

OPTIONAL: BEFORE / AFTER PHOTOS
The Before/After slider shows clean placeholders. To use real photos, make a
folder named "assets" next to index.html and add these files (Nano Banana
prompts were provided in chat):
  assets/ba_whitening_before.jpg   assets/ba_whitening_after.jpg
  assets/ba_makeover_before.jpg    assets/ba_makeover_after.jpg
  assets/ba_implants_before.jpg    assets/ba_implants_after.jpg

THINGS TO UPDATE BEFORE GOING LIVE
- Email: happyteethdental.blr@gmail.com is a placeholder. Find & replace it
  with your real address.
- Footer Instagram / Facebook links currently point to "#"
  (your Facebook page is facebook.com/happyteeth008 if you want to use it).

Phone / WhatsApp +91 98864 96453 is wired in everywhere, and every
Book Appointment button opens the popup that sends details to WhatsApp.
