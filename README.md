# Ieva Strekaite: six-week 1:1 coaching landing

Single static page (`index.html` + `public/assets/`). Client of AdCulture Media.

```
npm install
npm run dev
npm run build
```

## Funnel

Fit check (3 questions + name, email, WhatsApp) → embedded Calendly "Free Discovery Call", prefilled.
The answers travel in Calendly's first custom question (`a1`), so Ieva sees them even without a CRM.

## Before running ads

- `META_PIXEL_ID` (bottom of `index.html`): empty. When set, the cookie banner appears and the pixel loads only after consent. Events: `PageView`, `Lead` (form), `Schedule` (Calendly booking).
- `WEBHOOK_URL`: empty. Paste the GHL inbound webhook to receive leads who don't finish booking.
- Check Calendly has a first custom question on the event, otherwise the quiz answers are dropped.
- Replace the short privacy text with Ieva's real privacy policy.
- Ieva to approve: client screenshots (written consent), the "Meet your coach" first-person text, her Instagram quote, the "Is this therapy?" answer and showing the €1,500 price.
