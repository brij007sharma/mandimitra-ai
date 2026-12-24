# MandiMitra AI

**Know the price. Count the cost. Choose with confidence.**

A Hindi-first, voice-first assistant that helps a small farmer choose where to sell by ranking nearby mandis on estimated net return after transport, handling and commission — not just the headline rate.

**Live demo:** https://muse.ai/s/mandimitra-ai-demo-xkl78vxyxfxhhg8/zBlktVzafffKNtfq9ifVJnQBcLZyZGXsk-i1ENE9NAE

Built solo by Brij Sharma for Adaptics 2026 (20–22 December 2026).

🏆 **Top 30 out of 1,128 participants — Adaptics 2026 Open Innovation Hackathon (solo entry).**

![MandiMitra AI — Top 30 out of 1,128 participants at Adaptics 2026](assets/mandimitra-top30-card.svg)

## The problem

Most Indian operational holdings are small, so a higher quoted price at a farther mandi can still leave a farmer with less once travel and handling are counted. Existing price portals show rates; they do not answer the personal question: “Given my quantity and my village, where will I actually earn the most?”

## How it works

1. The farmer enters crop, quantity and village by tap, type or voice.
2. MandiMitra compares nearby mandis (Rampur, Bareilly, Moradabad, Shahjahanpur, Pilibhit) using price, distance and editable transport/handling/commission assumptions.
3. It ranks options by estimated net return and explains why, in plain Hindi (with an English toggle).
4. The farmer can save a plan and opt in to FPO/group shared-load matching so small lots can share transport.

## Data

Prices are daily AGMARKNET modal prices accessed through the keyless Mandi Price API (`https://mandi-api.onrender.com/v1/prices?state=Uttar%20Pradesh&commodity=<Commodity>`), shown with source and arrival date. These are daily, not real-time. The page attempts a live fetch on open and also embeds the latest records fetched on 19 December 2026, labelled with their arrival dates, so real prices show even if the fetch is blocked. Moradabad and any crop/mandi without a record show a clearly labelled demo price; stale prices are flagged rather than hidden. Estimates are advisory, never a guaranteed sale price — the farmer always decides.

## Differentiation

AGMARKNET publishes prices and e-NAM enables digital trade. MandiMitra complements both with a personal, last-mile comparison — price, quantity, distance and shared transport in one answer, in the farmer's language. It is the decision layer before the trip, not another marketplace.

## Run locally

Open `index.html` in any modern browser. No build step or API key is required; the page attempts a client-side live fetch, with embedded latest AGMARKNET records (19 Dec 2026) shown if the fetch fails, and labelled demo prices only where no record exists.

## What's next

Pilot with one crop cluster and one FPO, measuring time to compare, estimated versus actual sale price, transport cost per quintal before and after load-sharing, and repeat usage. Then add languages, weather/arrivals and opt-in WhatsApp/SMS alerts; prediction only after data quality is proven.
