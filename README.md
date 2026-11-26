# Alper Caterers: single-page website

No backend, no database, no build step. Open `index.html` in a browser to preview, or drag this whole folder onto Netlify Drop (app.netlify.com/drop). Cloudflare Pages and GitHub Pages work too.

## What is real and what is demo
Real (from the client): name, logo, colours, tagline, WhatsApp 0720 113 703, email fngugi79@gmail.com, Instagram @alper.events, 15 event and food photos.
DEMO, replace before launch: service prices, menu items and prices, the five reviews, the FAQ answers (deposit %, delivery areas) and the "Nairobi, Kenya" location line.

## Edit in one place
The `CONFIG` block at the bottom of `index.html` holds the WhatsApp number, brand name, Instagram handle, Google review link and the reviews list. Colours and fonts are the `:root` tokens at the top of the file.

## Photos
All photos are in `images/`, optimised to 70 to 200 KB each. Where they appear: hero (team + mint ice cream), service cards (tent, corporate crowd, canapés, outdoor serving), menu (salads plus five dish thumbnails), "Our setup" mosaic (rooftop buffet, breakfast service, gold buffet stations). To swap a photo, replace the file and keep its name.
Notes for the client:
- One earlier photo (a political-party event) was left out on purpose: it shows identifiable people and a party banner.
- The corporate-event photo (`corporate.jpg`) has one guest's face blurred and looks AI-edited. Confirm it is theirs to use, or swap it for an original.
- The breakfast photo was cropped to remove another business's signage.
- Guests are recognisable in a few photos; it is good practice to confirm consent.

## Booking and reviews
- The date field is a custom calendar: every past date is greyed out, struck through and unclickable, and the previous-month arrow is disabled in the current month. It uses the visitor's local date and re-checks on submit. Short-notice dates show a warning, and the page encourages booking 2 to 8 weeks ahead.
- The booking form and the review form open WhatsApp with a ready-written message, and always show a small panel with "Open WhatsApp", "Copy message" and the number, so a blocked link (embedded previews, strict networks, popup blockers) never dead-ends. Nothing is stored on a server.
- When you approve a review, add it to `CONFIG.reviews`; the average and star bars update by themselves.

## Making other clients look different
Copy the folder and change the palette tokens, the fonts, the hero concept and the section order. Never reuse a palette between clients.
