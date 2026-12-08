# Newark Price Check and Proposed Sample Menu

**Reviewed:** December 8, 2026  
**Purpose:** Respond to outside-task feedback that visitors wanted prices for more services and wanted to see the selected service's price while requesting it.

## Method and limits

I compared the public booking menus of Newark businesses for services with the closest visible match. These businesses do not offer identical packages, timing, products, or inclusions, so their prices are reference points rather than direct equivalencies. The figures below are proposed classroom sample prices for the fictional Morrow Beauty Studio. They are not owner-approved prices, quotes, or market research; costs, labor, product use, and margins have not been calculated. Services that depend heavily on hair length, product use, style, or design retain a starting price or require a consultation.

## Local reference points

| Newark menu | Observed menu prices | Relevance |
|---|---|---|
| [Transcending Styles on Square](https://square.site/book/7SN3E7WZBAECH/transcending-styles-newark-nj) | Women's haircut $50; blowouts $20 short, $35 medium, and $45 long; eyebrow waxing $8. | Haircut, blowout, and brow reference points. |
| [Beautyychick Studios on GlossGenius](https://beautyychickstudios.glossgenius.com/services) | Root touch-up $95; face-framing highlights $150+ and partial highlights $220+; signature facial $85+; brow wax $20; classic lash set $120; volume lash set $175; lash lift $80. | Newark salon menu with hair, skin, brow, and lash listings. |
| [Arch Theory on GlossGenius](https://archtheory.glossgenius.com/services) | Brow shape $30; brow shape and tint $60. | Brow shaping and tint reference points. |
| [Bella Nail Lounge and Beauty Bar on Setmore](https://bellanaillounge.setmore.com/) | Express manicure $30; gel manicure $40 without soak / $50 with soak for a new client; express pedicure $45; gel pedicure $55. | Newark manicure and pedicure examples; add-ons and soak-off change the price. |
| [Ani's Beauty Salon on GlossGenius](https://anibeautysalon.glossgenius.com/services) | Natural makeup $60+; soft glam $70+; glam $80+; birthday makeup $90+. | Makeup service examples with different looks and durations. |

## Proposed Morrow sample prices

| Morrow service | Proposed sample price | Reference and decision |
|---|---:|---|
| Everyday Haircut | From $35 | Lower than the $50 women's haircut listing at Transcending Styles; the service inclusions are not identical. |
| Layered Haircut | From $45 | Between the basic haircut sample and local $50 haircut example; final rate would depend on consultation and styling scope. |
| Blowout | From $35 | Matches the medium-length blowout example at Transcending Styles; Morrow labels it a starting price because length and styling needs differ. |
| Root Touch-Up | From $75 | Below Beautyychick's $95 full root touch-up; not a like-for-like guarantee. |
| Highlights | From $170 | Below the observed $220+ partial highlight listing; Morrow's sample does not specify an exact technique or inclusions, so a consultation may change the quote. |
| Color Correction | Consultation required | The work varies too much for a responsible fixed sample price. The request form says a quote follows consultation. |
| Glow Facial — 30 Minutes | $50 | Below the observed $85+ signature facial listing; duration and treatment are not identical. |
| Custom Facial — 60 Minutes | From $85 | Uses the same starting point as the local $85+ facial listing as a provisional estimate. |
| Extended Facial — 90 Minutes | From $125 | Provisional duration-based sample; local listing is not an identical 90-minute treatment. |
| Brow Shaping | From $20 | Matches the $20 local brow wax example and is below Arch Theory's $30 brow-shape service. |
| Brow Shaping & Tint | From $45 | Below Arch Theory's $60 shape-and-tint example; service methods may differ. |
| Classic Manicure | From $30 | Matches Bella's $30 express manicure; scope and polish may differ. |
| Gel Manicure | From $35 | Slightly below Bella's $40 gel manicure without soak; removal/soak is not included in this sample. |
| Pedicure | From $40 | Below Bella's $45 express pedicure; upgrades are not included. |
| Nail Art | From $5 per nail | A per-nail sample makes the variable design cost explicit; final art is agreed before the request. |
| Classic Lash Extensions | From $100 | Below Beautyychick's $120 classic full set. |
| Volume Lash Extensions | From $140 | Below Beautyychick's $175 volume full set. |
| Lash Lift | $65 | Below Beautyychick's $80 lash lift. |
| Natural Makeup | From $50 | Below Ani's $60+ natural makeup listing; included items differ. |
| Soft Glam Makeup | From $70 | At Ani's $70+ listing's starting point; package details differ. |
| Special Occasion Makeup | From $90 | Comparable in broad purpose to Ani's $80–$90 glam/birthday listings; duration and included products may differ. |

## Implementation decision

Show every service's sample price or consultation rule on `services.html`. On `booking.html`, show the selected service's sample price immediately after the service selector changes, before the request can be submitted. The displayed note says the price is an example, not a confirmed quote. The request-storage schema remains unchanged: contact name and email are not saved; only the request ID, service, preferred date/time, and pending status are retained locally.

Sources were viewed on December 8, 2026. Prices and menus can change; recheck them before describing these estimates as current business pricing.
