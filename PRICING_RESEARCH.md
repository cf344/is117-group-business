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
| [Visions Barber Shop on Goldie](https://book.heygoldie.com/Visions-Barber-Salon) | Haircut $30+; haircut and beard grooming $35+; cornrows $75+; box braids $85+; two-strand twists $90+; loc retwist $100+. | Newark references for cuts/grooming and braid, twist, and loc services. |
| [Magic Fingaz on Square](https://square.site/book/ZMABAB0CKD60H/magic-fingaz-newark-nj) | Partial sew-in $135; closure sew-in $165; ponytail $80; re-twist/style $90. | Newark sew-in, extension, ponytail, and loc-style references. Some prices may vary. |
| [Dream Beauty Services in Newark](https://hellorevelle.com/salons/dream-beauty-services-newark-nj) | Menu examples include ponytail $55, sew-in weaving $175, braids, twists, cornrows, locs, and haircuts. | Additional service-breadth reference. The profile aggregates menu details and links to the business booking page; inclusions vary by service. |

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
| Short or Clipper Cut | From $30 | Matches Visions' $30+ haircut reference; cut type, length, and finish affect the quote. |
| Haircut & Beard Grooming | From $35 | Matches Visions' combined haircut-and-beard starting price; sample is available to any guest requesting the service. |
| Braids: Cornrows or Box Braids | Cornrows from $75; box braids from $85 | Matches Visions' separate starting prices; length, design, density, and whether hair is included affect the quote. |
| Twists or Loc Styling | Two-strand twists from $90; loc retwist from $100 | Matches Visions' two starting prices; length and added styling may change the quote. |
| Sew-In or Weave Installation | Partial sew-in sample from $135 | Matches Magic Fingaz's partial sew-in listing; method, hair supply, and length affect total cost. |
| Ponytail Styling | From $50 | At the lower end of local Newark menus ($50–$80 examples); design, prep, length, and hair supply affect price. |

## Implementation decision

Show every service's sample price or consultation rule on `services.html`. On `booking.html`, allow up to five selected services and show an individual sample price or consultation rule for each before submission. Do not calculate a package total because service inclusions and starting prices differ. Save the selected service names as an array with the request ID, preferred date/time, and pending status; contact name and email are not saved. The confirmation lists all requested services.

The expanded menu is inclusive by service technique and hair needs, not by race or gender. Consultation is needed to confirm stylist fit, prep, hair supply, and a final price. Figures are classroom estimates, not owner-approved prices or cost/margin-validated rates.

Sources were viewed on December 7, 2026. Prices and menus can change; recheck them before describing these estimates as current business pricing.
