# Appointment request form — peer-review checklist

**Updated:** November 23, 2026 (Eastern)
**Status:** AI-assisted test run and teammate review completed on the published demo; the local `member-1-home-services` checkout does not contain Clara's newer form, so the review target was the published site, cross-checked against `main` at commit `80b113c305ceb554626a32f4f147a24f4644fa73`. This is a front-end demonstration, not a real booking service.

## Before testing

- [ ] Record the branch/commit or deployed URL, browser, operating system, and test date.
- [ ] Use invented test details only; do not enter real customer information.
- [ ] Confirm the environment is safe for test submissions and note whether it stores or sends data.

## Test record — November 23, 2026

**Target:** [Published appointment form](https://cf344.github.io/is117-group-business/booking.html) and [confirmation page](https://cf344.github.io/is117-group-business/confirmation.html), with the matching files on [main at the reviewed commit](https://github.com/cf344/is117-group-business/commit/80b113c305ceb554626a32f4f147a24f4644fa73).
**Environment:** Integrated Chromium browser; responsive viewport sizes 320, 375, and 390 CSS px; fictional test name/email only.

- **Required fields — observed:** Submitting the blank form stayed on the form and moved focus to the required service select (native browser validation).
- **Invalid inputs — observed:** A malformed email was blocked by native validation. A whitespace-only name produced “Please enter a valid name” and focused the name field. A past time on today's date produced “Please choose a future appointment date and time” and focused the time field.
- **Valid request and confirmation — observed:** A fictional request reached confirmation with the selected service, date, time, request ID, and “Pending Approval” status. Reloading the confirmation URL restored the same request. An unknown ID showed an error state without displaying request details.
- **Privacy — observed:** The form and confirmation disclose that this is a demo and no real salon receives the request. Code review confirmed local storage includes service/date/time/status only; name and email are not included.
- **Mobile — observed:** The homepage, form, services page, and confirmation had no horizontal overflow in the tested 320–390 px widths. This does not replace testing on physical phones, landscape, or 200% zoom.
- **Homepage/services connection — observed:** Homepage and services-page appointment links reached `booking.html`. The service choice was not preselected, but the form offers a labeled service dropdown.
- **Keyboard — partial:** Tab traversed the navigation, every form field, submit button, and return link in order, then continued through the page without a trap. The native date/time controls expose multiple tab stops. Labels are associated and focus styling is defined. My browser run did not test screen-reader announcements, operation of each control by keyboard, or 200% zoom; Omari's separate screen-reader report is recorded below.
- **Screen reader — reviewer-reported:** Omari reports that the screen reader worked as intended during their review. The screen reader/browser combination and specific controls checked were not recorded, and I did not independently verify this result. Add the assistive technology, browser/device, and controls checked if available.

**Review outcome:** The tested paths worked as described; no blocking defect was observed. The reviewer also reported that the service dropdown, entering name/email, and screen reader worked as intended. A separate low-priority suggestion from the AI-assisted check is to carry a service selection into the form when a visitor starts from a service-specific menu link; this is not part of issue #3. Screen-reader specifics were not recorded. Keep the peer review open until any accepted issue #3 change is verified and a peer retries it.

## Human peer-review notes — Omari, November 23, 2026

These are the reviewer's observations and recommendations from their own pass; the details below have not been independently reproduced in the browser run above.

### Observed by reviewer

- The date control constrained month and day segments to plausible ranges: months below 1 or above 12 were corrected to 01 or 12, and days below 1 or above 31 were similarly adjusted.
- The year segment appeared to accept years far in the past or future (examples reported: 1900, 19000, and 200000).
- The time field allowed typed input without showing which appointment times are actually available.

### Recommendations

1. **Date range — investigate (highest priority):** Keep the earliest date at today and define a reasonable booking horizon based on the team's policy. Use the date input's supported min/max constraints and validation so a year far outside that window cannot be submitted. Do not limit the year to only the current calendar year if valid appointments may occur next year.
2. **Time availability — investigate:** Either show available time choices based on the demo's stated schedule, or label the entered time as a preference and explain that it is subject to confirmation. Do not present unavailable slots as bookable.
3. **Additional notes — optional enhancement:** Consider an optional notes field for non-sensitive requests (for example, preferred style or hair-service context). Explain that it is optional and how it is stored; do not solicit medical or other sensitive details. The current demo intentionally does not store contact information, so any notes-storage decision needs to preserve an accurate privacy notice.

### GitHub issue

Created November 23, 2026: [#3 — Peer review: constrain appointment dates and clarify time availability](https://github.com/cf344/is117-group-business/issues/3). It records the review observations, recommendations, acceptance checks, and asks the team to document its decision. A follow-up comment records that the dropdown, name/email entry, and overall form flow worked as intended in the review. The reviewer also reported that the screen reader worked as intended; tool/browser details are not yet documented. The issue remains open for Clara/team review and subsequent verification/retry.

## Quick checklist

### Form inputs and feedback

- [ ] Submit with each required field empty. Are required fields identified, errors specific, and entered values retained for correction?
- [ ] Try a valid request using invented contact details. Can the customer choose or confirm a service and provide an appointment preference?
- [ ] Try malformed email/phone values, any unsupported date/time, and unusually long text. Are errors understandable and associated with the relevant field?
- [ ] Check that optional fields are clearly optional, input formats are explained, and the submit control prevents accidental duplicate submissions.
- [ ] Check that the selected service and any displayed price are understandable; do not imply an unapproved draft price is final.

### Mobile responsiveness

- [ ] Check a narrow phone viewport (320–375 CSS px) and a common phone viewport (390 CSS px), in portrait and landscape if available.
- [ ] Can users read labels, errors, service details, and the submit control without horizontal scrolling or clipped content?
- [ ] Are controls comfortably tappable, spacing usable, and the keyboard opened with the appropriate input type?
- [ ] Does the page remain usable at 200% zoom and when the on-screen keyboard is open?

### Keyboard accessibility

- [ ] Complete the flow using only Tab, Shift+Tab, Enter, and Space. Is the focus order logical and visible?
- [ ] Can every field, choice, link, and button be reached and operated without a pointer? Is there any keyboard trap?
- [ ] Does every control have a persistent, programmatic label? Are required state and instructions available to assistive technology?
- [ ] On validation failure, is the error announced or otherwise discoverable, and can the user move to the invalid field and correct it?
- [ ] After a successful request, is the confirmation announced or easy to find without losing keyboard context?

### Homepage, services, and confirmation connection

- [ ] From the homepage, does the primary appointment action reach the form? Can the customer return to the homepage or service menu?
- [ ] From a service detail, does the request action carry the selected service into the form or make it easy to select it?
- [ ] Does the form explain what happens after submission and whether the customer is requesting a visit or booking a confirmed time?
- [ ] After a valid submission, does the confirmation page clearly say the request was received, summarize the relevant next step, and link back to services/home?
- [ ] On errors, refresh, or back navigation, are users protected from accidental duplicate submission or loss of entered data where practical?
- [ ] Does the confirmation appear only after a real successful submission? No success-shaped message for a failed or unavailable request.

## Log useful feedback in a GitHub issue

For each issue, include:

- **Environment:** branch/commit or URL, browser/device, viewport, date.
- **Steps to reproduce:** numbered, concise actions using fictional test data.
- **Expected / observed:** what should happen versus what actually happened.
- **Impact:** what task is blocked or confusing; include a screenshot only if it contains no personal data.
- **Decision and follow-up:** implement, investigate, defer, or decline with a reason; link any change and verification; ask the reviewer to retry before closing a resolved issue.

## Current site limitation

The published pages store demo appointment details in the visitor's local browser only. They do not send a request to a salon, reserve an appointment, or process payment. The review above applies only to the published demo and commit listed in the test record; stale branches such as `member-1-home-services` may not include the current form.

---

## Member 2 — Appointment Form and Website Retesting

**Tester:** Clara (@cf344)

**Date:** November 23, 2026

**Website:** https://cf344.github.io/is117-group-business/

**Related issue:** [Issue #3](https://github.com/cf344/is117-group-business/issues/3)

### Changes Made After Peer Review

After reviewing Omari's feedback, I updated the appointment form to limit appointment requests to the next 90 days. I also added an explanation that the selected appointment time is a preference and is subject to approval.

I decided not to add an optional notes field because I wanted to keep the form simple and avoid collecting unnecessary customer information.

### Manual Testing Results

| Test | Observed Result | Status |
|---|---|---|
| Past appointment dates | Past dates were rejected. | Passed |
| Dates beyond 90 days | Dates outside the booking window were rejected. | Passed |
| Valid appointment request | The form accepted valid information. | Passed |
| Confirmation page | Correct appointment information was displayed. | Passed |
| Refresh confirmation page | Saved appointment details remained visible. | Passed |
| Unique request IDs | Two separate requests generated different IDs. | Passed |
| Mobile responsiveness | The website worked on mobile. | Passed |
| Keyboard navigation | Keyboard navigation worked. | Passed |

### Testing Summary

All eight manual tests passed. The updated appointment form rejected invalid dates while continuing to accept valid appointment requests. The confirmation page and local storage also worked as expected during my tests.

### What I Learned

This testing helped me understand why peer feedback is important. Even when a website works, there can still be improvements that make it clearer and easier to use. Retesting after making changes also helped me confirm that the improvements did not interfere with the existing features.

### Next Steps

Ask Omari to review and retest the updated appointment form before closing Issue #3. Detailed browser, device, viewport, and commit information was not recorded during this test.


## Member 3 — Confirmation improvement retest checklist (December 7, 2026)

**Code owner:** Tas (@itssfariha-lab). **Peer reviewer:** Clara (@cf344). **Issue:** [#7](https://github.com/cf344/is117-group-business/issues/7).

**Change under review:** Readable confirmation date/time; Copy Request ID; Copy Confirmation Link; status feedback. No changes to saved data or privacy scope.

| Check | Expected result | Observed result |
|---|---|---|
| A fictional future booking | Correct service and readable date/time, Pending Approval | Pending manual verification |
| Copy request ID | Clipboard contains exactly the visible ID | Pending manual verification |
| Copy confirmation link | Same-browser pasted URL reopens saved request | Pending manual verification |
| Missing ID | Error is shown; copy controls are hidden | Pending manual verification |
| Keyboard-only operation | Both buttons can be reached and activated | Pending manual verification |
| Phone-sized screen | Controls remain readable without overflow | Pending manual verification |
| Clara's retest | Reviewer confirms or reports remaining issues | Pending peer retest |

Record date, browser, device/viewport, specific observations, and commit/PR link after performing the tests. Do not convert the expectations above into claimed results without testing.


## A/B entry paths — local preview (December 7, 2026)

**Target:** branch `plan-ab-checkpoint`, served locally at `http://127.0.0.1:8000/`. These results are local preview checks, not published-site or outside-team user results.

| Check | Observed result | Status |
|---|---|---|
| Comparison hub | Both version links and the shared Maya task prompt were visible. | Passed |
| Version A service-first path | A opened the services menu at Facials. “Glow Facial — 30 Minutes,” $50, and its request link were visible. The request link opened the shared form with Glow Facial selected. | Passed |
| Version B quick-book path | B displayed the same task, $50 sample price, demo disclaimer, and direct request link. The link opened the shared form with Glow Facial selected. | Passed |
| Keyboard start | One Tab from the page focused the Morrow home link before the comparison link. Full keyboard-only task completion and button activation were not checked. | Partial |
| Phone viewport | At 375 × 812 CSS px, the Version B title and task text wrapped in the visible viewport. A full-page overflow, landscape, physical-phone, and booking-form check remain to be done. | Partial |
| Team member device check | Omari reports checking the keyboard and phone requirements on a laptop and personal phone and says both work. Browser, OS, viewport, and specific controls were not recorded, so this is teammate-reported and not independently reproduced here. | Reported |
| Storage and confirmation | No request was submitted in this preview, so localStorage reload and confirmation behavior were not retested in this pass. | Not run |
| Outside-team comparison | Omari reports that one participant completed both paths easily in about 30 seconds per version. The report did not identify the participant or confirm outside-team status, test order, device/browser, or task-back explanation. | Reported; details to confirm |

Use fictional data only for any later submission. Existing form behavior says names and email are not stored; localStorage saves the request ID, service, preferred date/time, and pending status. A saved request can be found by reloading its confirmation URL in the same browser while that browser's storage remains available.

## A/B participant feedback and pricing improvement (December 8, 2026)

**Source:** Omari's report of one participant trying both versions. The participant's name was not recorded. Whether the participant was outside the team, the test order, browser/device, exact timings, and the requested task explanation were not recorded; confirm those details before treating the outside-team checkpoint as complete.

**Observed, as reported:** The participant completed the same task in both versions, said both were easy, and took about 30 seconds per version. No difficulty was reported. This is a one-person usability observation, not proof that either version is generally faster or preferred.

**Feedback:** The participant wanted prices for the other services and wanted to see the selected price while filling out the appointment request.

**Decision and change:** Accepted. The services page now displays proposed sample prices for listed services and preserves a consultation step for color correction. The booking form shows the selected service's sample price before submission. Local Newark menu comparisons and the rationale for the proposed figures are recorded in [PRICING_RESEARCH.md](PRICING_RESEARCH.md). Prices are educational examples; costs and margins have not been verified.

**Version choice:** Omari chooses Version A because it begins with a broader service menu and helps a budget-conscious visitor compare sample prices before requesting. Both versions had similar reported ease/time, so this is an audience-fit decision rather than a measured performance win.

**Retest:** A follow-up was reported by Omari: the participant found Maya's listing easily and reported no confusion, but said the price should show during the appointment request. The booking form has a selected-service price summary; the report does not establish whether it failed to appear, was overlooked, or needs stronger placement. Investigate on the published page and ask the participant to retry after any needed change. Browser/device/date and other test details were not supplied. Omari's keyboard/phone check is separately teammate-reported, not independently reproduced here.

## Final Version follow-up — service-first path

**Selected experience:** The former Version A service-first path is now the Final Version and default customer experience. Version B is retained only as the course comparison prototype unless Professor Williams directs otherwise.

**Participant report (reported by Omari; test date/device/browser not supplied):** The participant easily found Maya's service listing and reported no confusion. They said the price should show during the appointment request.

**Decision:** Keep the price-visibility feedback open for investigation. The published booking-form source includes a selected-service summary intended to show the sample price before submission. The participant's comment means we need to verify the live flow and discover whether the price was absent, overlooked, or not prominent enough; do not claim the issue is resolved based only on code inspection.

**Retest steps:** Open the Final Version; browse to Maya's 30-minute facial; follow its request link; verify the facial is selected and the sample price is immediately visible near the service control; ask the same participant to complete the request without coaching and explain the price/status. Use fictional details only. Record date, browser/device, what the participant saw, any hesitation, result, and commit/PR. If the price is not noticed, improve its placement/wording and ask the participant to retry. No name or personal contact data is needed.

## Review 4 — inclusive service menu and multi-service requests (December 7, 2026)

**Feedback source:** Omari relayed the reviewer's feedback. The reviewer found Maya's listing easily and reported no confusion; they suggested adding multiple services to one request and broadening the service menu inclusively. Reviewer name, team status, test environment, and date are not recorded here.

**Issue:** [#14 — Review 4: inclusive hair services and multi-service appointment requests](https://github.com/cf344/is117-group-business/issues/14).

**Decision:** Accepted. Services are grouped by technique/style rather than race or gender. The compact additions include short/clipper cuts and beard grooming, braids/cornrows/box braids, twists/loc styling, sew-in/weave installation, and ponytail styling. A request can list up to five services with a separate proposed sample price for each and one shared preferred date/time. Prices are classroom examples informed by public Newark menus, not approved quotes or validated costs. Consultation confirms stylist fit, supplies, timing, and final quote.

**Implementation location:** Branch `improve-inclusive-services`. Updated `services.html`, `booking.html`, `appointment-storage.js`, and `confirmation.html`; updated the plan, README, and pricing research. Requests store the selected service names, preferred date/time, status, and request ID in same-browser localStorage. Name, email, phone, and sensitive notes are not saved.

| Check | Expected result | Status |
|---|---|---|
| Inclusive menu | Technique-based categories include the services listed above without race/gender segregation. | Implemented; published check pending |
| Add/remove services | Add/remove controls work up to five; each selected service's sample price appears. | Implemented; browser check pending |
| Multiple-service confirmation | Fictional request with 2+ services lists each selection, shared date/time, and Pending Approval. | Browser check pending |
| Reload and compatibility | Same-browser reload restores the request; older one-service records still display. | Browser check pending |
| Keyboard and phone | Task can be completed by keyboard and on a phone viewport without clipping/overflow. | Browser check pending |
| Real peer retry | Student outside the team tries without coaching, records any sticking point, and repeats after the change. | Pending; do not claim Review 4 complete until recorded |

Use fictional information only. Record the published URL/commit, device/browser, actual observations, and peer's retry before marking the issue complete. No automated test or human peer result is claimed in this record.

## Review 4 follow-up — service menu and links (December 7, 2026)

**Reviewer-reported:** The reviewer said adding multiple services works as intended. They also reported that the new hair options were visible in the booking form but missing from Services & Prices, and only Glow Facial offered a service-specific request link. This is relayed feedback; the reviewer identity and environment were not recorded, and this agent did not reproduce the multiple-service result.

**Decision and local change:** Accepted both menu corrections. Services & Prices now includes the recently added cuts, grooming, braids, twists/locs, sew-in/weave, and ponytail services. Every listed service has a request link that preselects its matching option in the booking form; Color Correction is labeled as a consultation to match the form option. The broader concept remains a beauty salon, with hair services as one category alongside facials, brows, nails, lashes, and makeup.

**Retest:** [Issue #14](https://github.com/cf344/is117-group-business/issues/14) records the peer report and asks for another attempt after publication. Verify a newly added hair request is preselected with its sample price, add another service and check confirmation, then try a non-hair service. Record the live URL, browser/device, and observed result. Until then, publishing and independent retest are pending.

**Service scope note:** A broad beauty-salon identity does not imply every hairstyle is offered. The menu keeps a concise set of representative styles (cuts/grooming, braids, twists/locs, sew-ins/weaves, ponytails); consultation confirms stylist experience, availability, prep, supplies, and final quote before a real appointment. The prototype makes no claim about an operating salon's staff capabilities.

## Latest published-version results (December 7, 2026)

**Target:** Morrow Beauty Studio on GitHub Pages after merged PR #16: [Services & Prices](https://cf344.github.io/is117-group-business/services.html) and shared appointment flow. Reports below were relayed by Omari; browser/device models, viewport, and exact steps were not captured unless stated.

| Check | Reported result | Evidence/status |
|---|---|---|
| Newly added hair service from menu | Reviewer says the service preselects in the Beauty Service field, its sample price is visible, and the request flow works. | Peer-reported pass; see [Issue #14](https://github.com/cf344/is117-group-business/issues/14). Reviewer identity and outside-team status not recorded. |
| Multiple services | Reviewer says multiple services can be selected and work as intended. | Peer-reported pass. It is not separately documented whether a two-service submission was then reloaded and restored. |
| Price visibility | Reviewer says selected-service price is visible on the latest live version. | Peer-reported pass; see [Issue #12](https://github.com/cf344/is117-group-business/issues/12). The initial report did not capture browser/device or the participant's explanation of price/status. |
| Phone and keyboard flow | Omari reports checking the latest live site on a phone and by keyboard on a laptop; a service led to the form and a request could be completed. | Teammate-reported pass. Phone model/browser/viewport and specific keyboard sequence were not recorded. |
| Confirmation and reference | Omari reports the submitted request remained available with a reference ID. | Teammate-reported. A reload-specific result and activation of Copy Request ID / Copy Confirmation Link were not stated. See the supplementary note on [Issue #7](https://github.com/cf344/is117-group-business/issues/7). |

Issue #7 was already closed by Tas. Omari's latest report is supplementary and does not verify the two copy controls individually. Issue #12 and Issue #14 now include the latest reviewer report. Keep any check marked unverified unless someone records the actual step/result. For the Review 4 outside-team requirement, confirm the reviewer was outside the team and add available browser/device/task details before closing Issue #14.
