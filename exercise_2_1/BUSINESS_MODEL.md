# Business Model and Sustainability Plan

## Purpose and market fit

FUTMinna Campus Transit is intended to help Nigerian universities communicate shuttle routes and arrival estimates despite constrained budgets, variable mobile data, intermittent connectivity, and differing campus operations. The project should be useful without a paid contract. Revenue should fund reliable deployments, maintenance, security response, and community work rather than restrict basic access to transit information.

A university pilot should validate willingness to pay, network conditions, procurement timelines, and operating costs before setting prices. Quotes should be denominated in naira where possible, reviewed as exchange rates and local hosting costs change, and tailored to each institution's fleet and service expectations.

## Strategy A: Open core with optional enterprise modules

Keep the API, standard route and vehicle tracking, basic mobile clients, and self-hosting documentation open under AGPLv3. Sell separately licensed capabilities such as institutional SSO, advanced audit exports, multi-campus administration, high-availability clustering, and extended operational dashboards. Offer paid setup and support as add-ons.

**Advantages:** Recurring enterprise feature revenue can fund engineering; universities that require formal identity integration, audit evidence, or high availability have a clear paid path; the public core remains inspectable and self-hostable.

**Risks:** The line between essential and paid functionality can erode trust, split the contributor community, and make the open version unattractive to campuses with the greatest need. Some enterprise features may be difficult to maintain separately. Commercial modules also require a clear support and update commitment.

**Use when:** Multiple universities demonstrate demand for specific advanced capabilities and the project can maintain a stable, useful open core. Publish a feature boundary and make security fixes available to all users.

## Strategy B: Managed SaaS and support

Offer the same AGPLv3 core to everyone, and charge institutions for managed hosting, deployment, backups, monitoring, SLA-backed support, training, custom integrations, and optional data migration. Offer self-hosting instructions so a campus can retain its own infrastructure and data.

**Advantages:** Revenue is tied to real operational work and uptime rather than withholding basic product features. One maintained codebase benefits hosted and self-hosted users. Universities can start with a pilot and move to a service contract after validating value.

**Risks:** Hosting has recurring costs, including connectivity, backups, observability, and incident response. Currency and infrastructure changes affect margins. The provider takes on operational and privacy responsibilities, while procurement and payment schedules may be slow. A managed service must not imply guaranteed connectivity beyond the provider's control.

**Use when:** Campuses value a local support contact and predictable operations, and the team can meet realistic service levels. State service windows, exclusions, data responsibilities, backup retention, and escalation paths in each contract.

## Recommended path

Start with managed SaaS and paid support around a complete, self-hostable open core. Customers pay for hosting and accountable service, while students and smaller campuses retain access to core software. Revisit open-core modules only after documented campus demand and community discussion. Any future commercial module should have a published boundary, clear license, and no dependency that makes basic safety or usability inaccessible to self-hosters.

Pilot with FUTMinna and invite a small number of other universities to evaluate the service. Measure route information freshness, service availability, operator workload, data use on low bandwidth, support volume, and cost per campus. Do not publish unsupported savings or performance claims. Use pilot results to define transparent tiers, such as self-hosted community, managed pilot, and managed campus, with scope-based quotes rather than a one-size-fits-all price.

## Intellectual property and licensing

- License the shared core under **GNU AGPLv3** so users can inspect, modify, and redistribute it; network users of modified versions receive the source rights required by the license.
- Include the complete license text in `LICENSE`. Identify third-party dependencies and preserve their license notices.
- Require contributors to confirm they have the right to submit their work and agree that contributions use the project license. Do not claim ownership of a contributor's unrelated work.
- Do not accept copied proprietary university code, credentials, maps, or datasets without documented permission and compatible terms.
- Protect project names and logos through clear trademark guidance. A free software license does not grant trademark rights.
- Keep customer-specific configuration and personal data out of public repositories. Contractually define data ownership, processing, retention, export, deletion, and incident handling.
- If a separate commercial license is later offered, use it only for code whose rights the project can validly license that way. Obtain explicit contributor copyright assignments or a suitable contributor license agreement first, explain the reason publicly, and do not retroactively change existing grants.

## Community trust and governance

Publish a roadmap, release notes, issue triage expectations, and a public record of material licensing or monetization changes. Invite campus operators, students, accessibility advocates, and local developers into design discussions. Keep core security updates public and coordinated, never require users to share sensitive location data to receive support, and provide an export path for campus data. Separate commercial customer support from technical decisions about project acceptance. Disclose conflicts of interest and use the same contribution criteria for community and commercial work.

## Sustainability measures

Review these measures quarterly with community input:

- Number and diversity of active campus deployments and contributors.
- Cost and support hours per deployment, plus renewal and pilot conversion rates.
- Availability and incident response against each campus's agreed service level.
- Route data freshness, mobile data use, and usability under intermittent connectivity.
- Time to review community contributions and resolve high-priority issues.
- Security fixes delivered, backup restore readiness, and privacy requests completed.

If service revenue cannot cover a safe operating level, reduce supported scope transparently rather than promising unfunded availability. Reinvest a stated portion of service revenue into maintenance, documentation, and community support.
