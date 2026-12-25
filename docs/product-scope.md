# Product scope

## Product boundary

CreatorSignalMesh is intended to help brands evaluate creators and influencer partnerships before and after campaign activity using evidence about audience fit, engagement authenticity, brand safety, expected reach, cost, and campaign outcomes.

The product focus is creator/influencer decision intelligence. It is not simply a creator directory, a social publishing tool, an ad-buying platform, or an autonomous partnership and campaign executor.

## Capability areas in the product concept

| Area | Intended purpose | Documentation status |
|---|---|---|
| Creator discovery | Identify potential creators relevant to a brand, campaign, or audience. | Part of the stated concept; platform coverage and discovery sources remain open. |
| Audience fit | Examine whether audience evidence aligns with intended target requirements. | Part of the stated concept; data coverage and fit definitions remain open. |
| Engagement authenticity | Surface engagement patterns that may merit further validation. | Intended capability; no definitive fraud determination is established. |
| Brand safety | Organize content and context for review against brand requirements. | Part of the stated concept; taxonomy and review policy remain open. |
| Reach and cost | Compare estimates, commercial terms, and expected campaign cost. | Part of the stated concept; measurement and pricing sources remain open. |
| Campaign outcomes | Review available post-partnership performance evidence. | Intended capability; outcome definitions and attribution remain open. |
| Investment decision support | Explain evidence and uncertainty behind creator shortlists. | Intended capability; final selection and approval remain human-owned. |

## Product-level expectations

Future outputs should:
- identify creator, platform, source, measurement period, and data coverage;
- distinguish creator-provided or platform-estimated metrics from independently verified evidence;
- expose the basis for audience-fit and engagement signals;
- distinguish an authenticity signal from a definitive fraud finding;
- provide context and reviewability for brand-safety flags;
- distinguish expected reach from delivered campaign outcomes;
- expose commercial-cost assumptions and included deliverables; and
- preserve human review and approval for creator selection and campaign decisions.

These are product expectations to validate, not measured properties or existing implementation guarantees.

## Human and organizational authority boundary

Brands and authorized campaign teams retain responsibility for selecting creators, contacting them, negotiating terms, approving partnerships, allocating budgets, approving content, activating campaigns, and evaluating commercial performance.

CreatorSignalMesh is not documented as an autonomous partnership agent. It does not blacklist creators, make accusations, contact creators, negotiate, sign agreements, make payments, or activate campaigns.

## Non-goals and boundaries

- **Not a generic creator directory.** The product focus is evidence-led creator investment decisions.
- **Not definitive fraud detection.** Engagement patterns are signals for review, not proof of fake activity.
- **Not an automatic brand-safety verdict.** Content and context require human assessment against brand policy.
- **Not guaranteed reach.** Estimated audience and reach are not guaranteed campaign delivery.
- **Not guaranteed ROI.** Historical or expected outcomes do not establish future financial return.
- **Not campaign activation.** The product does not buy media, publish content, or execute campaigns.
- **Not a contractual authority.** Partnership, payment, and usage-right decisions remain with authorized parties.
- **Not a proven deployed product.** This documentation does not establish implementation, creator coverage, customer adoption, or measured campaign outcomes.

## Scope still to be resolved

Initial buyer/user workflow; target creator categories and markets; supported platforms and data rights; audience-fit definitions; authenticity evidence and thresholds; brand-safety taxonomy and review; reach and cost definitions; creator value methodology; campaign outcome measures and attribution; fairness and dispute processes; privacy, retention, and audit; and measurable evaluation criteria remain open.

## Relationship to implementation

This document describes only the product-level scope currently supported by the concept. It intentionally does not prescribe social-platform APIs, scraping, identity matching, authenticity algorithms, brand-safety models, creator scoring, attribution methods, campaign activation integrations, data schemas, APIs, databases, programming languages, model providers, or deployment topology.
