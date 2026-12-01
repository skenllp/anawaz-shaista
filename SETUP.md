# Setup: Alnawaz Kureshi & Adv. Shaista wedding invitation

## Files to upload
index.html, config.js, og-image.jpg, location-qr.png, couple.mp4, hero-poster.jpg, gate-bg.jpg, blue-bg.jpg, song.mp3
Host them in one folder (Vercel, Netlify, GitHub Pages, etc.). Wishes only save when the site is online.

## 1. Website address
Already set to https://anawaz-shaista.vercel.app/ (canonical, og:url, og:image, twitter:image). If you use a different address, replace it in index.html.

## 2. Guest wishes
Every wish opens WhatsApp to +91 96624 04949 with the guest's name and message ready to send (number set in config.js as WHATSAPP_NUMBER). The guest must press Send in WhatsApp.

### Optional: show wishes live on the page with Firebase (use a NEW project for this wedding)
1. Go to console.firebase.google.com, create a project, then add a Web app (</>).
2. Copy apiKey, authDomain, projectId and appId into FIREBASE in config.js.
3. Build > Firestore Database > Create database (production mode).
4. Rules tab: paste the rules below and Publish.

rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    match /wishes/{id} {
      allow read: if true;
      allow create: if request.resource.data.keys().hasOnly(['name','text','createdAt'])
        && request.resource.data.name is string && request.resource.data.name.size() > 0 && request.resource.data.name.size() <= 60
        && request.resource.data.text is string && request.resource.data.text.size() > 0 && request.resource.data.text.size() <= 400;
      allow update, delete: if false;
    }
  }
}

Anyone can read and add wishes; nobody can edit or delete them from the site. Delete unwanted wishes in the Firebase console. The Firebase web keys are meant to be public. Until config.js is filled in, the site runs in preview mode (a wish shows only on that visitor's screen).

## 3. Location QR code
The Venue buttons open a Google Maps search for "Kings Resort, Sayli Road, Beside Namo Medical College, Silvassa, Dadra & Nagar Haveli". The original card's QR destination was not available. When you have it, replace the Google Maps links (search for `google.com/maps/search`) in index.html with that link, and regenerate location-qr.png for it.

## Notes
- No RSVP form on this site (not requested).
- Countdown targets the Nikah, 19 December 2026, 7:00 PM IST. After that it shows a thank-you message.
- The "Add to calendar" buttons use a 7:00 PM to 11:00 PM slot as a default length. Edit the `dates=` values if you want different end times.
