
# Morrow Beauty Studio — IS117 Group Business Project

## Project Overview

Morrow Beauty Studio is a beauty salon website developed as part of our IS117 Group Business project at NJIT.

Our goal is to create a welcoming, organized, and user-friendly website where customers can explore beauty services, review sample prices, and request appointments online.

Throughout this project, our group uses research, teamwork, design decisions, programming, and peer feedback to improve the customer experience.

This website is an educational demonstration. It does not process real payments or reserve actual appointments.

## Project Links

- [Published Website](https://cf344.github.io/is117-group-business/)
- [Final Version — service first](https://cf344.github.io/is117-group-business/version-a.html)
- [Services and Prices](https://cf344.github.io/is117-group-business/services.html)
- [Appointment Request Form](https://cf344.github.io/is117-group-business/booking.html)
- [A/B Comparison Hub — course evidence](https://cf344.github.io/is117-group-business/ab-test.html)
- [Version B — comparison prototype](https://cf344.github.io/is117-group-business/version-b.html)
- [Pricing research and proposed sample prices](PRICING_RESEARCH.md)
- [GitHub Repository](https://github.com/cf344/is117-group-business)
- [GitHub Issues](https://github.com/cf344/is117-group-business/issues)
- [Pull Requests](https://github.com/cf344/is117-group-business/pulls)

## Business Information

**Business Name:** Morrow Beauty Studio

**Business Type:** Beauty Salon

**Brand Promise:** Everyday care, thoughtfully done.

**Target Audience:** College students, young adults, and everyday customers looking for convenient and accessible beauty services.

**Business Goal:** Make exploring beauty services and requesting appointments simple, comfortable, and convenient.

### Services

Our website offers six beauty service categories:

- Hair
- Facials
- Brows
- Nails
- Lashes
- Makeup

Proposed sample prices are shown for listed services; color correction requires a consultation. These figures are educational estimates, not actual salon quotes or verified business prices. See [PRICING_RESEARCH.md](PRICING_RESEARCH.md) for local Newark reference menus and limitations.

## Main Website Features

### 1. Homepage and Services

- Introduces Morrow Beauty Studio.
- Displays six beauty service categories.
- Provides service descriptions and sample prices.
- Includes clear website navigation.
- Provides direct access to the appointment request form.

### 2. Appointment Booking

- Allows visitors to request up to five services in one appointment request.
- Includes inclusive cuts and grooming, braids, twists, locs, sew-ins/weaves, and ponytail styling options for guests of all genders and hair textures.
- Allows visitors to choose a preferred date and time.
- Includes fictional name and email fields.
- Validates required information.
- Prevents past appointment dates and times.
- Provides readable form fields and helpful error messages.

### 3. Appointment Confirmation

- Generates a unique appointment request ID.
- Displays all requested services, date, and time.
- Clearly displays the pending approval status.
- Saves appointment information using browser localStorage.
- Allows saved requests to be retrieved using their confirmation URL in the same browser.
- Provides navigation back to the homepage or appointment form.

### 4. Accessibility and Responsive Design

- Responsive desktop, tablet, and mobile layouts.
- Readable typography.
- Visible keyboard focus indicators.
- Clearly labeled form fields.
- Consistent navigation across website pages.
- Reduced-motion support.

These features have been implemented in the website code. Final manual verification results will be recorded separately.

## Team Members and Work Division

| Team Member | GitHub Username | Main Responsibility |
|---|---|---|
| Omari | @ors2222 | Homepage, services, pricing, and shared styling |
| Clara | @cf344 | Appointment booking, validation, and website integration |
| Tas | @itssfariha-lab | Confirmation page, request IDs, and browser storage |

### Member 1 — Omari

#### Research

- Research existing beauty salon websites.
- Compare service menus, pricing, and navigation.
- Document research sources and observations.
- Contribute to audience and business positioning decisions.

#### Development

- Develop the homepage.
- Develop the services and pricing page.
- Create the original shared stylesheet.
- Establish the Morrow Beauty Studio visual identity.

#### Testing Responsibility

- Review Clara's appointment form.
- Test required fields and form validation.
- Record feedback and verification results.

### Member 2 — Clara

#### Research

- Research the European Wax Center website.
- Examine the appointment booking experience.
- Identify ways to simplify the appointment request process.

#### Development

- Develop the appointment request form.
- Implement service, date, time, and contact fields.
- Implement form validation.
- Improve form readability.
- Connect the appointment form to the confirmation system.
- Integrate the website pages using consistent branding, services, navigation, and styling.

#### Testing Responsibility

- Review Tas's confirmation page.
- Verify that appointment details are displayed correctly.
- Test saved appointment retrieval.
- Record feedback and verification results.

### Member 3 — Tas

#### Research

- Research GlossGenius salon website and booking tools.
- Examine customer trust, website design, and appointment features.
- Contribute to brand decisions and honest persuasion techniques.

#### Development

- Develop the appointment confirmation page.
- Generate unique appointment request IDs.
- Implement browser-based appointment storage.
- Retrieve saved appointment information.
- Handle missing or unsuccessful appointment requests.

#### Testing Responsibility

- Review Omari's homepage and services.
- Check navigation and pricing visibility.
- Review responsive design.
- Record feedback and verification results.

### Shared Responsibilities

All three members are responsible for:

- Research and planning.
- Meaningful programming contributions.
- Identifiable GitHub commits.
- Peer review and feedback.
- Testing and verification.
- Explaining their individual contributions.
- Maintaining accurate project documentation.

The work division is intended to balance programming and total project responsibilities. Actual contributions are documented through GitHub history and individual project records.

## Research

Our research examines existing beauty salon websites and salon booking tools to understand how businesses present services, communicate prices, and simplify appointment requests.

### Research Sources

| Source | Researcher | Research Focus |
|---|---|---|
| Salon I Am | Omari | Services and pricing |
| Hina's Salon | Omari | Service organization and customer information |
| Lush Atelier | Omari | Branding and service presentation |
| European Wax Center | Clara | Appointment booking and usability |
| GlossGenius | Tas | Salon website and booking tools |

### Original Sources

- [Salon I Am](https://saloniamnj.com/services/)
- [Hina's Salon](https://www.hinassalon.com/services)
- [Lush Atelier](https://lushateliersalon.com/)
- [European Wax Center](https://waxcenter.com/)
- [GlossGenius Salon Software](https://glossgenius.com/customers/salon-software)
- [GlossGenius Website Builder](https://glossgenius.com/custom-website-builder)

Detailed observations, research dates, evidence, and assumptions are documented in the individual research files.

GlossGenius was reviewed as a salon software and website-building resource rather than as an individual salon website.

## Business Positioning

### Position A — Accessible Everyday Beauty

- Welcoming and approachable experience.
- Clear sample pricing.
- Convenient appointment requests.
- Suitable for students and everyday customers.

### Position B — Premium Beauty Experience

- Luxury-oriented service presentation.
- Elegant and minimalist branding.
- Specialized beauty services.
- Greater emphasis on personalized experiences.

### Selected Direction

Morrow Beauty Studio follows Position A, Accessible Everyday Beauty.

This direction supports our goal of making beauty services easy to explore and appointment requests simple to complete.

## Customer Persona Hypotheses

### Persona 1 — College Student

- Wants convenient appointment requests.
- May prefer accessible prices.
- May use a mobile phone to browse services.
- Wants to understand prices before requesting an appointment.

### Persona 2 — Working Professional

- Wants an organized appointment process.
- May prioritize convenience and service quality.
- Wants clear service descriptions.
- May prefer flexible scheduling options.

These personas are planning hypotheses, not verified findings from customer interviews.

## Brand and Design

### Brand Personality

- Welcoming
- Calm
- Friendly
- Accessible
- Trustworthy

### Visual Identity

- Cream and warm neutral backgrounds.
- Sage green and dark green accents.
- Serif headings.
- Readable sans-serif body text.
- Rounded cards and buttons.
- Organized service categories.

### Honest Persuasion

Our website uses two primary honest persuasion techniques:

1. Transparent pricing: Customers can review sample prices before requesting an appointment. Unestablished prices are clearly identified.

2. Clear appointment status: Customers are informed that requests are pending approval and do not represent confirmed appointments.

The website does not use fake reviews, misleading discounts, false urgency, or guaranteed appointment availability.

## Alternative Website Approaches

### Approach A — Service-First Booking

Visitors browse the services and sample prices before opening the appointment request form.

### Approach B — Quick Booking

Visitors access the appointment form directly and select their preferred service from the form.

### Current Implementation

The current website supports both navigation paths:

- Browse services before requesting an appointment.
- Open the appointment form directly from the homepage.

This allows visitors to choose the path that best fits their needs.

A separate comparison and observed peer-testing results are still needed before claiming that one approach performs better than the other.

## Customer Journey

1. Open the Morrow Beauty Studio homepage.
2. Explore beauty services and sample prices.
3. Open the appointment request form.
4. Select a preferred service.
5. Choose a future appointment date and time.
6. Enter fictional contact information.
7. Submit the appointment request.
8. View the request ID and appointment details.
9. Review the pending approval status.
10. Return to the homepage or request another appointment.

## Technical Implementation

The website uses:

- HTML for page structure.
- CSS for styling and responsive layouts.
- JavaScript for form validation and appointment functionality.
- Browser localStorage for saving and retrieving demo appointment requests.
- GitHub for collaboration and version control.
- GitHub Pages for website publication.

### Data Privacy

The appointment storage system saves:

- Unique request ID.
- Selected services (up to five).
- Preferred date.
- Preferred time.
- Pending appointment status.

Names and email addresses are not stored or transmitted.

The website does not use a live salon reservation system or process real payments.

## Website Files

| File | Purpose |
|---|---|
| index.html | Homepage and salon introduction |
| services.html | Service descriptions and sample prices |
| booking.html | Appointment request form and validation |
| confirmation.html | Appointment request confirmation |
| appointment-storage.js | Saving appointment requests |
| styles.css | Shared website styling and responsive design |

## Testing and Quality Assurance

| Tester | Assigned Feature |
|---|---|
| Omari | Appointment form and validation |
| Clara | Confirmation and appointment storage |
| Tas | Homepage, services, and navigation |

### Verification Checklist

- [ ] Homepage navigation works correctly.
- [ ] All six service categories are visible, including the expanded hair services.
- [ ] Service links open the correct sections.
- [ ] Appointment buttons open the booking form.
- [ ] Required fields reject empty submissions.
- [ ] Invalid email addresses are rejected.
- [ ] Past appointment dates and times are rejected.
- [ ] Valid requests open the confirmation page.
- [ ] Confirmation displays the correct service, date, and time.
- [ ] A unique request ID is displayed.
- [ ] Pending approval status is visible.
- [ ] Saved requests can be retrieved in the same browser.
- [ ] Mobile navigation and layout work correctly.
- [ ] Keyboard navigation works correctly.
- [ ] Peer feedback is documented and addressed.

Checks will be marked complete only after actual testing.

## Peer Review Process

Our group uses GitHub Issues to document peer feedback.

1. Request a review of a specific feature.
2. Record feedback in a GitHub issue.
3. Decide whether to implement, investigate, defer, or decline the suggestion.
4. Explain the decision.
5. Make necessary changes.
6. Link the relevant commit or pull request.
7. Retest the feature.
8. Record the observed result.
9. Close the issue when the feedback has been resolved and verified.

## Project Documentation

### Existing Documentation

- [README.md](README.md) — Project overview and responsibilities.
- [RESEARCH.md](RESEARCH.md) — Salon website research and comparisons.
- [MEMBER2_RESEARCH.md](MEMBER2_RESEARCH.md) — Clara's booking research.
- [MEMBER3_RESEARCH.md](MEMBER3_RESEARCH.md) — Tas's design and booking research.
- [DESIGN.md](DESIGN.md) — Brand identity and design decisions.
- [QA.md](QA.md) — Quality assurance and testing record.
- [LEARNING.md](LEARNING.md) — Omari's individual learning and project reflection.
- [PRICING_RESEARCH.md](PRICING_RESEARCH.md) — Newark price references and proposed educational sample prices.

### Remaining Documentation

- [PLAN.md](PLAN.md) — Customer goal, user stories, A/B paths, team roles, AI review decisions, and checks.

Audience research and persona hypotheses are included in the shared research and project documentation.

## GitHub Workflow

Our team uses GitHub to collaborate, track changes, and document individual contributions.

Our workflow includes:

- Meaningful commits.
- Feature branches and pull requests where appropriate.
- Shared integration updates.
- GitHub Issues for peer feedback.
- Documented testing and verification.

## Project Status

**Current Stage:** Website integration, testing, and documentation.

### Implemented

- [x] Business concept and brand identity.
- [x] Team responsibilities.
- [x] Website research.
- [x] Business positioning comparison.
- [x] Customer persona hypotheses.
- [x] Homepage.
- [x] Services and pricing page.
- [x] Appointment request form.
- [x] Form validation.
- [x] Appointment confirmation page.
- [x] Browser-based appointment storage.
- [x] Consistent branding across website pages.
- [x] Shared responsive styling.
- [x] GitHub Pages publication.

### Remaining Work

- [x] Merge the A/B comparison entry pages into `main` (PR #10).
- [x] Merge sample service prices and the selected-service price summary (PR #11).
- [x] Select service-first as the Final Version and default site path; keep Version B as course comparison evidence unless Professor Williams directs otherwise.
- [ ] Investigate Final Version price visibility and retest with the participant ([Issue #12](https://github.com/cf344/is117-group-business/issues/12)).
- [ ] Confirm GitHub Pages routes load after deployment.
- [ ] Confirm the A/B participant was outside the team; record the task-back, test order, device/browser, and timing details.
- [ ] Investigate why the participant did not see the price in the request flow; ask them to retry the Final Version after any needed visibility improvement and record the result.
- [ ] Ask Clara to retest the confirmation-page improvement and record the result for Issue #7.
- [ ] Verify the latest published website.
- [ ] Update design and research documentation.
- [ ] Complete the shared project plan.
- [ ] Perform individual feature testing.
- [x] Omari reports keyboard and phone checks on a laptop and personal phone; add device/browser details if available.
- [ ] Complete peer review through GitHub Issues.
- [ ] Address and retest feedback.
- [ ] Record observed results in QA.md.
- [ ] Prepare the final project submission.

## AI Usage

Our group uses AI tools to support brainstorming, project organization, documentation, coding, and website integration.

AI-assisted work is reviewed by team members. Research claims must be checked against original sources, and website functionality must be verified through actual testing.

Our team remains responsible for all final decisions, code, research, verification, and submitted work.

---

Morrow Beauty Studio

IS117 Group Business Project — NJIT

2026

Morrow uses the broader beauty-salon label because its concept includes hair, facials, brows, nails, lashes, and makeup. Hair is a significant menu category within that wider offering. The [U.S. Census Bureau NAICS definition for Beauty Salons](https://www.census.gov/naics/?details=812112&input=812112&year=2022) includes hair services, facials, and makeup.
