# Prompt para Lovable

```
This landing page already exists in my GitHub repo ignacionavarrorios/ieva-strekaite-coaching-lp. Read index.html and public/assets/ and rebuild it in React + Tailwind so it looks and behaves the same. Do not redesign it.

Keep:
- Fonts Cinzel (headings), EB Garamond (body) and Allura (signature only). Colours: #12100E ink, #241B15 walnut, #C5A35A gold, #E6CD92 soft gold, #7D6128 deep gold, #F1EADD ivory, #FBF7EF paper.
- Hero: headline and fit check only, centred over the slatted walnut wall. The fit check header has her round profile photo. No large photo in the hero.
- Section order: hero, Meet Ieva (the event photo shown whole, then a short letter on a paper card signed "Ieva xx"), client messages, "Capable, busy and still last on your own list" (headline, "If you are feeling...", three items), "Here's how we work on each part in the programme", six weeks, what's included, rules, free call, FAQ.
- "Here's how we work on each part in the programme": a simple list, each of the three feelings next to what the programme does with it. No scroll animation.
- Fit check: 3 single-tap questions, then name, email and WhatsApp. The first question repeats near the end of the page and continues in the hero form.
- On submit: send the lead to WEBHOOK_URL if set (never block the user for more than 4 seconds), then show the Calendly inline embed of https://calendly.com/ieva-strekaite/discoverycall prefilled with name, email, a1 (WhatsApp and quiz answers) and the utm_ parameters.
- Meta pixel only after cookie consent. Events: PageView, Lead on submit, Schedule on calendly.event_scheduled from https://calendly.com.
- Sticky "Book your free call" button, hidden while a form is on screen.

Copy rules: keep every text exactly as it is. Do not add testimonials, results, numbers, urgency or guarantees. No em dashes. The client screenshots stay as images.
```
