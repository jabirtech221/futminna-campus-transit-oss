# Answers — Exercise 2.1

## Repository structure

The Lab Exercise 2.1 deliverables are grouped in [`exercise_2_1/`](exercise_2_1/README.md). The project keeps its active `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, and `BUSINESS_MODEL.md` at the repository root. GitHub issue forms are kept in `.github/ISSUE_TEMPLATE/`, where GitHub can load them. Matching copies are included in the exercise folder as a self-contained submission package.

## Monetization comparison and recommendation

The open-core option can earn money by licensing advanced features such as SSO, audit exports, and high availability. It may fit universities with enterprise requirements, but drawing a fair line between free and paid capabilities is difficult. If important safety or usability features are reserved for paying campuses, the community may lose trust and smaller institutions may be excluded.

Managed SaaS earns revenue from hosting, backups, monitoring, support, training, and integrations while keeping the core software available for self-hosting under AGPLv3. This makes service delivery the paid value and leaves the core accessible to campuses with different budgets. It also means the operator must take responsibility for privacy, uptime commitments, and support costs.

For an early Nigerian university rollout, I recommend starting with managed hosting and support around a complete self-hostable core. Begin with a FUTMinna pilot, learn actual operating costs and campus needs, and use that evidence to prepare transparent naira-denominated quotes. Avoid promising service levels beyond what the hosting and support team can reliably provide. Consider paid enterprise modules only if multiple campuses request them and their boundary is discussed publicly.

## Intellectual property and community trust

AGPLv3 gives users rights to inspect, modify, and redistribute the core, including source access requirements for modified network services. Contributions should be accepted under the project license only from people who have the right to submit them. A future dual-license offer would require the project to hold the rights needed for relicensing, so contributor copyright assignments or a suitable contributor agreement must be obtained before relying on that model. Customer data, credentials, proprietary campus code, and unlicensed datasets should not be placed in the public repository.

Trust depends on publishing licensing and roadmap changes, keeping core security fixes available, protecting sensitive location data, and giving self-hosting campuses a practical way to export their data. Commercial support should not change the technical criteria used to review community contributions.

## Governance choices

Branch prefixes (`feature/`, `fix/`, `docs/`, and related types) make work easy to identify. Conventional Commit messages make change history consistent. Pull request criteria ask contributors to connect work to an issue, explain behavior changes, include suitable tests or explain why they do not apply, document privacy and security effects, and resolve review feedback. The issue forms collect reproducible information while reminding reporters not to share personal data or live coordinates.
