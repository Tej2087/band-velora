# Band Velora responsive website

Responsive laptop/desktop/mobile event website. The original logo and UPI QR are included as supplied.

## Free registration setup
1. Create a free Tally account at https://tally.so.
2. Create a form with: Full name (required), WhatsApp number (required), payment screenshot upload (required; PNG/JPG; max 10 MB).
3. In the form settings, enable self email notifications and set recipient to bulibulika07@gmail.com.
4. Customize the Thank You screen to say the booking is received and payment is pending manual verification.
5. Open Share → Embed, copy the iframe code.
6. In `index.html`, find `<div class="tally-placeholder">` inside `id="tallyEmbed"` and replace that placeholder div with the iframe code from Tally. Keep the surrounding `tally-wrap` div.
7. Host this folder on a free static host (for example GitHub Pages or Netlify free tier). Keep `assets/` alongside `index.html`.

Tally free currently supports unlimited forms/submissions and file uploads up to 10 MB per file. Tally stores the submissions and uploaded files in its dashboard. Email notifications to the form owner are available. Check current terms and fair-use limits before publishing.

WhatsApp auto-messaging is not included: official automated WhatsApp messages require a WhatsApp Business Platform provider and may incur charges. Use the WhatsApp contact link for manual follow-up. No payment is automatically verified; check the actual UPI credit before confirming a ticket.

## Preview
Double-click `index.html` on a Mac to preview the layout. The Tally form won't appear until you embed your published Tally form.
