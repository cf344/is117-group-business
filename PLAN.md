
# PLAN.md — Morrow Beauty Studio

**Course:** IS117 — NJIT

**Project:** Group Business Website

**Team Members:** Omari, Clara, and Tas

**Updated:** December 8, 2026

**Status:** A/B entry pages are live on GitHub Pages after [PR #10](https://github.com/cf344/is117-group-business/pull/10), and the service pricing and booking price summary are merged in [PR #11](https://github.com/cf344/is117-group-business/pull/11). The team selected the service-first path as the **Final Version** and default customer experience. Version B remains available only as the A/B comparison prototype unless Professor Williams asks otherwise. In a follow-up report, the participant found Maya's service listing easily with no confusion, but said the price should show during the appointment request. The form already contains a selected-service price summary; confirm why the participant did not see it and retest after any visibility change. Tester/date/device details remain incomplete. Clara's Issue #7 retry is also unconfirmed.

## 1. Project Goal

Our goal is to develop a welcoming and easy-to-use beauty salon website that allows visitors to explore services, understand sample prices, and request appointments without unnecessary steps.

The website is an educational demonstration and does not process real payments or reserve actual appointments.

## 2. Target Audience

**Customer:** Maya, a fictional NJIT student with a limited budget who wants to plan a short facial around her class schedule.

**Goal:** Find the 30-minute facial's sample price, request it for a future date and preferred time, and understand whether the appointment is confirmed.

**Finish state:** Maya sees a saved demo request with one or more requested services, preferred date and time, unique request ID, and **Pending Approval** status. No real salon receives a booking.

Our primary audience includes college students and young adults looking for convenient beauty services.

Our secondary audience includes everyday customers and working professionals who value clear pricing, organized information, and convenient appointment requests.

These audience preferences are planning hypotheses that require further verification.

## 3. Alternative Approaches

### Approach A — Service-First Booking

Visitors explore available services and sample prices before opening the appointment form.

Advantages:

- Helps visitors compare services.
- Provides pricing information before booking.
- Supports customers who are unsure which service to choose.

Potential limitation:

- Requires additional navigation before reaching the appointment form.

### Approach B — Quick Booking

Visitors open the appointment form directly from the homepage and select their preferred service.

Advantages:

- Reduces navigation steps.
- Helps returning visitors who already know what they want.
- Makes appointment requests convenient.

Potential limitation:

- Visitors may skip important service and pricing information.

### Comparison Plan

The same task is available in two clickable entry paths on GitHub Pages. Version A starts at the service menu so a visitor finds the 30-minute facial and its sample price before opening the request form. Version B shows the same service and sample price on a short booking page and opens the request form with that service selected. The booking form, confirmation, local storage, brand palette, type, and wording about pending approval are shared.

Both versions use the same task prompt and shared booking flow. One participant reportedly completed both easily in about 30 seconds per version. The report did not include the participant's name, confirmation that they were outside the team, the test order, device/browser, or whether they explained Maya's task back first. Treat this as an incomplete formative report; it does not prove one design is faster or preferred.

## 4. User Stories

### User Story 1 — Find a Service and Price

As Maya, I want to find the 30-minute facial and its sample price so that I can decide whether it fits my budget.

**Steps:** Open Version A or B; locate the 30-minute facial; read the price label; continue to request that service.

**Expected result:** Maya finds “Glow Facial — 30 Minutes” and the $50 sample price, with the page explaining that prices are examples.

### User Story 2 — Request a Preferred Time

As Maya, I want to request the facial for a future date and preferred time so that I can plan around classes.

**Steps:** Choose the 30-minute facial (and optionally another service), review each displayed sample price, select a date within the next 90 days, enter a preferred time and fictional contact details, and submit.

**Expected result:** Invalid or past dates are rejected; a valid request opens a confirmation listing every selected service and the preferred time. The time is described as a preference subject to approval.

### User Story 3 — Understand the Result

As Maya, I want a clear result after submission so that I know whether a real appointment was reserved.

**Steps:** Submit the valid demo request; review the confirmation message and details.

**Expected result:** The page displays the request ID, requested services, readable date and time, and Pending Approval; it states this is a demo and no reservation was made.

### User Story 4 — Retrieve the Request

As Maya, I want to reload the confirmation in the same browser so that I can review the request I just made.

**Steps:** Copy the confirmation link or retain the URL; reload it in the same browser profile.

**Expected result:** The same request details reappear if local browser storage has not been cleared; an unknown ID shows an error without exposing details.

### User Story 5 — Compare Two Paths

As a project reviewer, I want to try the same customer task in both entry paths so that I can explain which path better supports finding the price and submitting a request.

**Steps:** Start from the comparison hub; try the provided task in A and B without coaching; report steps, hesitation, finish state, and preference.

**Expected result:** The team has comparable observations for both paths and records a launch choice based on those observations, not on an untested assumption.

## 5. Essential Features and Observable Checks

| Feature | Observable success check | Owner |
|---|---|---|
| Homepage | All six service categories are visible and navigation links work. | Omari |
| Services and pricing | Visitors can find a service description and its sample price or unconfirmed pricing label. | Omari |
| Inclusive hair menu | Hair options are grouped by technique and style for all guests, without sorting services by race or gender. | Omari; Clara reviews |
| Multiple-service request | Visitors can add/remove up to five services and see each sample price before submitting. | Omari; Tas reviews |
| Appointment form | Visitors can select one or more services, a future date, and a preferred time. | Clara |
| Form validation | Empty fields, invalid emails, and past appointment dates or times are rejected. | Clara |
| Confirmation page | All displayed services, date, and time match the submitted information. | Tas |
| Unique request ID | Two separate appointment requests generate different IDs. | Tas |
| Browser storage | A saved appointment can be retrieved after reopening its confirmation URL in the same browser. | Tas |
| Responsive design | Pages remain readable and usable on desktop and mobile devices. | All members |
| Keyboard accessibility | Interactive elements can be reached and operated using the keyboard. | All members |

All checks require actual testing before being marked as passed.

## 6. Brand Promise and Visual Choices

### Brand Promise

Everyday care, thoughtfully done.

### Brand Archetype

Caregiver.

### Brand Personality

- Welcoming
- Calm
- Friendly
- Professional
- Approachable

### Visual Choices

- Cream and warm neutral backgrounds.
- Sage green and dark green accents.
- Serif headings.
- Readable sans-serif body text.
- Rounded cards and buttons.
- Consistent navigation.
- Organized service categories.

These choices are intended to create a comfortable and welcoming customer experience.

## 7. Honest Persuasion

### Transparent Pricing

Visitors can review sample prices before requesting an appointment.

The service menu now lists proposed sample prices or explains when a consultation is needed. The price labels are classroom estimates, not salon quotes; local references and the limits of the comparison are in [PRICING_RESEARCH.md](PRICING_RESEARCH.md).

Verification:

Ask a reviewer to find a price on the services menu and booking form and explain that it is an educational sample, not a confirmed quote.

### Clear Appointment Expectations

The website clearly explains that appointment requests are pending approval.

No real appointment is automatically confirmed.

Verification:

Ask a reviewer to submit a demo appointment request and explain whether an actual appointment has been reserved.

## 8. Technical Plan

### Frontend

- HTML for website structure.
- CSS for styling and responsive design.
- JavaScript for form validation and appointment functionality.

### Data Storage

Browser localStorage is used to save demo appointment requests.

The saved information includes:

- Unique appointment request ID.
- Selected services (up to five).
- Preferred appointment date.
- Preferred appointment time.
- Pending appointment status.

Names and email addresses are not stored or transmitted.

The website does not use a live booking backend or real payment system.

### Publication

The website is published using GitHub Pages.

## 9. Team Work Division

### Omari — Member 1

Research:

- Compare existing beauty salon websites.
- Examine service presentation, pricing, and navigation.

Programming:

- Homepage.
- Services and pricing page.
- Original shared stylesheet.

Testing:

- Review Clara's appointment form.
- Test required fields and validation.
- Document feedback and observed results.

### Clara — Member 2

Research:

- Review the European Wax Center booking experience.
- Identify ways to simplify appointment requests.

Programming:

- Appointment request form.
- Service selection.
- Date and time selection.
- Form validation.
- Website integration and consistency improvements.

Testing:

- Review Tas's confirmation page.
- Verify request details and unique IDs.
- Test browser storage and retrieval.
- Document feedback and observed results.

### Tas — Member 3

Research:

- Review GlossGenius salon website and appointment tools.
- Examine design, customer trust, and booking features.

Programming:

- Confirmation page.
- Unique appointment request IDs.
- Browser-based storage and retrieval.
- Missing-request error handling.

Testing:

- Review Omari's homepage and services.
- Test navigation and pricing visibility.
- Document feedback and observed results.

### Shared Responsibilities

All members contribute to research, programming, documentation, peer review, testing, and final project preparation.

GitHub commits and individual records will document actual contributions.

## 10. Peer Review Plan

| Reviewer | Work being reviewed | Main task |
|---|---|---|
| Omari | Clara's appointment form | Submit valid and invalid appointment requests. |
| Clara | Tas's confirmation and storage | Verify appointment details, request IDs, and saved request retrieval. |
| Tas | Omari's homepage and services | Find a service, understand its price, and navigate to booking. |

Each reviewer should:

1. Complete the assigned task.
2. Record actual observations.
3. Identify any problems or useful improvements.
4. Create a GitHub issue documenting feedback.
5. Allow the responsible member to respond.
6. Retest accepted changes.
7. Record the final result.

### Build A/B ownership and review

| Work item | Owner | Different reviewer | Deliverable/check |
|---|---|---|---|
| Version A service-first entry and price path | Omari (@ors2222) | Clara (@cf344) | Find the 30-minute facial and price, then reach the request form. |
| Version B quick-book entry and selected-service path | Clara (@cf344) | Tas (@itssfariha-lab) | Read the same sample price, open the request form, and confirm the service is selected. |
| Shared task hub, integration, and result log | Tas (@itssfariha-lab) | Omari (@ors2222) | Both links work; shared prompt is identical; no demo is described as a real booking. |
| Outside-team usability attempt and retry coordination | Omari coordinates; all members observe without coaching | Student outside the team | Same student attempts the task in both versions, explains the task back first, and repeats after the selected improvement. Record their name only with permission. |

Each reviewer checks the owner's work and records a result. The outside student is not coached during either attempt. Ask them to explain the customer, goal, and finish state back before starting; correct the plan if that explanation differs.

## 11. Comparing the Two Approaches

Both approaches should be evaluated using the same tasks.

### Task 1

Find the 30-minute facial, identify its sample price, and request an appointment.

### Task 2

Request a preferred beauty service for a future date and time, then locate the appointment request ID.

### Comparison Criteria

- Task completion.
- Number of navigation steps.
- Ease of finding information.
- Confusing instructions or controls.
- Understanding of the pending approval status.
- Reviewer preference and reasoning.

### Clickable GitHub Pages routes

- [Final Version — service first](https://cf344.github.io/is117-group-business/version-a.html) — selected default path; opens the service menu before the request form.
- [Services and prices](https://cf344.github.io/is117-group-business/services.html) — main customer flow for browsing and requesting a service.
- [A/B comparison hub](https://cf344.github.io/is117-group-business/ab-test.html) — class comparison record; Version B is retained here as a comparison prototype.
- [Version B comparison prototype](https://cf344.github.io/is117-group-business/version-b.html) — quick-book path retained for course evidence, not the default customer experience.

The shared booking form, confirmation page, local storage, visual identity, and pending-approval notice keep the task outcome consistent. The Final Version adds price discovery in the full menu; the comparison prototype puts that one price beside the direct action. These are small prototype paths, not two different booking systems.

### Participant feedback, selection, and revision

Omari reports that one participant could complete the task in both paths easily, taking about 30 seconds in each. The participant's only suggestions were to show prices for the other services and show the selected service's price while filling out the appointment request. The report did not include the participant's name, team status, test order/device, or a task-back explanation; confirm those details before claiming the outside-team checkpoint is fully documented.

**Selected path:** Omari chooses the service-first path (formerly Version A) as the **Final Version** and default customer experience. Both paths had similar reported completion time and ease, so there is no evidence that A outperformed B. The participant's follow-up says Maya's listing was easy to find with no confusion. The service-first path fits the chosen direction because Maya can inspect the full menu and compare sample prices before requesting. Version B remains available only for the required comparison unless Professor Williams directs otherwise.

**Feedback decision:** Accepted. The service menu now gives proposed sample prices for each listed service or explains when a consultation is needed. The shared request form displays the selected service's sample price before submission. Price examples are based on a small comparison of local Newark menus, are clearly labeled as educational examples, and have not been checked against operating costs or margins. Source notes and the price rationale are in [PRICING_RESEARCH.md](PRICING_RESEARCH.md).

**Follow-up result (reported by Omari):** The participant found Maya's listing easily and reported no confusion. They again said the price should appear during the appointment request. The current booking form contains a selected-service sample-price summary, so the report does not establish whether it was absent, overlooked, or insufficiently prominent. This price-visibility concern remains open for investigation and another retry.

**Next check:** Reproduce the Final Version path on the published site with a fictional request. Verify that the service is preselected and its sample price is visible beside the service choice before submission. Ask the same participant to repeat the request after any needed adjustment. Record browser/device/date and whether the participant noticed and understood the example price. Do not mark the concern resolved until the participant confirms.

### Outside-team task script and observation record

Give the participant this same prompt in both versions: “You are Maya, an NJIT student with a limited budget. Find the 30-minute facial's sample price and request it for a future date and a preferred time. Tell me when you believe you are finished.” Ask them first to explain Maya's goal and what the final screen should show. Do not point to controls or coach them. Use fictional contact data.

Record version order, date, device/browser, completion, elapsed time, navigation steps, wrong turns or questions, whether they understood the sample price and pending status, and their preference with reason. Avoid collecting personal contact information. A one-person report exists, but its missing details and outside-team status need follow-up; investigate and retest the Final Version price visibility under [Issue #12](https://github.com/cf344/is117-group-business/issues/12).

**Measure:** whether the participant completes the request correctly in each version; use a phone stopwatch to record elapsed time. This one-person comparison is formative and does not establish a general customer preference.

### AI review, one decision at a time

| Decision reviewed | AI suggestion | Team revision/decision |
|---|---|---|
| Customer and research claim | Treat student preferences as proven because competitor sites show similar patterns. | Rejected the overclaim. Maya is fictional and the audience traits remain hypotheses; the outside-team task will supply usability evidence, not customer-market proof. |
| A/B comparison | Change the whole site between versions. | Narrowed to two entry paths for one customer task while reusing the same booking and confirmation flow, so observations focus on service-first versus quick-book discovery. |
| Request data | Add a notes field to make the form more personal. | Declined. It is outside the task and would collect extra information. Keep name/email fictional and unsaved; store only request ID, selected service names, preferred date/time, and pending status locally. |
| Service-price feedback | Fill every unlabeled service price with a firm quote. | Accepted with limits. Add proposed sample starting prices informed by local menus, keep consultation-dependent work unquoted, label all amounts as classroom examples, show the selected service's amount before submission, and document that costs/margins are unverified. |
| Inclusive menu and combined requests | Group services by race or gender and require one request per service. | Revised: organize hair options by technique (cuts/grooming, braids, twists/locs, sew-ins/weaves, ponytails); welcome all guests; allow up to five service selections in one demo request and show a separate sample price for each. Final fit, supplies, and quote remain consultation-dependent. |

This AI-assisted review and the revisions were read and revised by the team. AI did not provide participant results or choose the launch path; Omari selected the service-first path based on the reported comparison and audience fit.

## 12. Project Milestones

### Research

- [x] Select the business concept.
- [x] Research existing salon websites.
- [x] Compare two business positions.
- [x] Develop two audience hypotheses.
- [x] Connect research to design decisions.

### Design and Development

- [x] Establish the brand identity.
- [x] Develop the homepage.
- [x] Develop the services page.
- [x] Develop the appointment form.
- [x] Implement form validation.
- [x] Develop the confirmation page.
- [x] Implement appointment storage.
- [x] Integrate website navigation.
- [x] Apply consistent branding.
- [x] Publish through GitHub Pages.

### Verification

- [ ] Verify the latest published website.
- [ ] Test navigation and service links.
- [ ] Test appointment form validation.
- [ ] Test confirmation and storage.
- [ ] Compare both booking approaches.
- [ ] Test mobile responsiveness.
- [ ] Test keyboard navigation.
- [ ] Complete peer review.
- [ ] Address feedback and retest.

### Final Documentation

- [x] README.md
- [x] RESEARCH.md
- [x] MEMBER2_RESEARCH.md
- [x] MEMBER3_RESEARCH.md
- [x] DESIGN.md
- [x] PLAN.md
- [ ] Update QA.md with observed results.
- [ ] Complete LEARNING.md.
- [ ] Prepare final submission links.

## 13. Definition of Done

The project will be considered complete when:

- All website pages are accessible.
- All essential features work as intended.
- Appointment requests are saved and retrieved correctly.
- Pricing and appointment expectations are clearly communicated.
- Mobile and keyboard checks are completed.
- All members have documented meaningful contributions.
- Peer feedback has been addressed and retested.
- Research, planning, and learning records are complete.
- The final website and documentation links are ready for submission.

## 14. Project Links

- [Published Website](https://cf344.github.io/is117-group-business/)
- [Services and Prices](https://cf344.github.io/is117-group-business/services.html)
- [Appointment Request Form](https://cf344.github.io/is117-group-business/booking.html)
- [GitHub Repository](https://github.com/cf344/is117-group-business)
- [GitHub Issues](https://github.com/cf344/is117-group-business/issues)
- [Research Documentation](RESEARCH.md)
- [Design Documentation](DESIGN.md)

## 15. AI Usage

AI assisted with brainstorming, organizing the project plan, documentation, coding, and website integration.

All team members are responsible for understanding their contributions, reviewing the code, verifying research claims, and recording actual testing results.

No unperformed tests or peer reviews are represented as completed.


## 16. Member 3 — Peer Review Improvement (December 7, 2026)

**Author:** Tas (@itssfariha-lab). **Reviewer:** Clara (@cf344).
**Feedback source:** [Issue #7](https://github.com/cf344/is117-group-business/issues/7).

Clara recommended two copy actions and clearer date/time formatting on the confirmation page. The proposed implementation adds **Copy Request ID** and **Copy Confirmation Link** controls with on-page success or failure feedback. The preferred date is shown as a full month/day/year and the preferred time uses a 12-hour clock. Stored request data, original request IDs, pending-approval status, and the browser-local privacy boundary are unchanged.

### Acceptance checks (run in browser after publishing)

1. Submit a fictional request, confirm the displayed date/time match the selected values, and verify that the status still says Pending Approval.
2. Use Copy Request ID and paste into a text field; it must match the displayed ID.
3. Use Copy Confirmation Link and paste into the address bar of the same browser; it must reopen the stored request. Check failure guidance if clipboard access is unavailable.
4. Reload the page; request details must still be present in the same browser. Open a fabricated/missing ID URL; the copy buttons must stay hidden.
5. Use Tab and Enter/Space to operate both buttons; check phone-width wrapping and visible focus.
6. Ask Clara to repeat the steps and record observed results in QA.md and Issue #7 before closing the issue.

This record documents the proposed change and test plan, not a claim that these browser checks or peer retest have been completed.

### Review 4 improvement record

Omari relayed feedback to add multiple services to one request and expand Morrow's inclusive hair menu. The team accepted it: organize services by technique rather than race/gender, allow up to five services with individual sample prices and one shared date/time, and retain consultation caveats. See [Issue #14](https://github.com/cf344/is117-group-business/issues/14) and the pending-vs-observed checklist in [QA.md](QA.md). Implementation is on branch improve-inclusive-services; keyboard, phone, reload, multi-service, and real outside-team peer retry checks are pending on the published update. The selected prices remain unvalidated classroom examples documented in [PRICING_RESEARCH.md](PRICING_RESEARCH.md).

**Review 4 follow-up:** The reviewer reports multiple-service selection works, but reports the new hair choices are missing from Services & Prices and only Glow Facial has a service-specific request link. The local Services & Prices page now lists those hair options and provides prefilled request links for every menu item. See [Issue #14](https://github.com/cf344/is117-group-business/issues/14) for the feedback and retest request; live publication and retry are pending.

**Latest report (December 7, 2026):** The reviewer reports that a newly listed hair service preselects in the request form, its sample price is visible, multi-service selection works, and the request flow completes. Omari separately reports completing the phone and keyboard checks and seeing the submitted request with a reference ID. These are reported results, not independently reproduced in this record; see [QA.md](QA.md), [Issue #12](https://github.com/cf344/is117-group-business/issues/12), [Issue #14](https://github.com/cf344/is117-group-business/issues/14), and [Issue #7](https://github.com/cf344/is117-group-business/issues/7). Reviewer identity/outside-team status and environment are not recorded. The multi-service reload, phone model/browser/viewport, and confirmation copy controls were not explicitly verified; document them only if actually checked.
