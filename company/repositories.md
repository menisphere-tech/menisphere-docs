# Menisphere Technologies — Organization repositories

This directory lists repositories visible to the organization audit and summarizes only their verified purpose and contents. A repository's description or intended scope is not evidence that implementation is present. Technology is listed only where inspected in code or manifests.

**Status key:** `Active documentation` means substantive documentation or implementation was visible; `Implementation verified` means code/configuration was inspected; `Purpose only` means GitHub metadata states an intended purpose but repository content was empty or inaccessible; `Private / limited inspection` means access did not permit a full content review.

## Menisphere Technologies — company and shared resources

| Repository | Purpose | Category | Status | Verified technology |
| --- | --- | --- | --- | --- |
| [.github](https://github.com/menisphere-tech/.github) | Organization profile and GitHub-wide public information | Company | Private repository; profile visibility depends on repository visibility | Not applicable |
| [Menisphere.tech](https://github.com/menisphere-tech/Menisphere.tech) | Company website repository, based on repository name; only a title-only README was accessible | Company website | Private / implementation not verified | Not verified |
| [menisphere-design](https://github.com/menisphere-tech/menisphere-design) | Branding and design assets, per repository description | Company design | Purpose only; repository content not available in audit | Not verified |

## GenKrishi — agriculture product ecosystem

| Repository | Purpose | Category | Status | Verified technology |
| --- | --- | --- | --- | --- |
| [Genkrishi_app](https://github.com/menisphere-tech/Genkrishi_app) | GenKrishi app monorepo with Expo client and embedded Express backend | Product implementation | Implementation verified; private | Expo, React, React Native, React Native Web, Node.js, Express, Mongoose, MongoDB, Firebase; OpenAI, Google Gemini and Sarvam integrations are present in configuration/dependencies |
| [Genkrishi](https://github.com/menisphere-tech/Genkrishi) | Repository is named for GenKrishi; purpose and contents were not verifiable from accessible files | Product | Private / limited inspection | Not verified |
| [menisphere-mobile](https://github.com/menisphere-tech/menisphere-mobile) | Intended mobile applications, according to repository description | Product engineering | Purpose only; repository size reported as empty | Not verified |
| [menisphere-web](https://github.com/menisphere-tech/menisphere-web) | Intended web applications and website, according to repository description | Product engineering | Purpose only; repository size reported as empty | Not verified |
| [menisphere-api](https://github.com/menisphere-tech/menisphere-api) | Intended backend APIs and services, according to repository description | Product engineering | Purpose only; repository size reported as empty | Not verified |

## AI and engineering

| Repository | Purpose | Category | Status | Verified technology |
| --- | --- | --- | --- | --- |
| [menisphere-ai](https://github.com/menisphere-tech/menisphere-ai) | Intended AI and machine-learning services, according to repository description | AI and engineering | Purpose only; repository size reported as empty | Not verified |

## Infrastructure and documentation

| Repository | Purpose | Category | Status | Verified technology |
| --- | --- | --- | --- | --- |
| [menisphere-docs](https://github.com/menisphere-tech/menisphere-docs) | Company, product, policy, legal and investor documentation | Documentation | Active documentation; public | Markdown |
| [menisphere-infra](https://github.com/menisphere-tech/menisphere-infra) | Intended infrastructure, DevOps and deployment configuration, per repository description | Infrastructure | Purpose only; repository size reported as empty | Not verified |

## Notes and follow-up

- The public `menisphere-*` engineering repositories listed as purpose-only should not be described as implemented until source files are available for review.
- `Genkrishi_app` currently combines an Expo application and an Express backend. Keep the monorepo intact while documenting and maintaining its app and backend separately; evaluate a split only after deployment ownership, dependency boundaries, and migration impact are understood.
- Confirm which repository is the canonical company website. `Menisphere.tech` is private and its implementation could not be verified; `menisphere-web` is public but appears empty from repository metadata.
- The `.github` repository was private during this audit. GitHub organization profile content is publicly displayed only when its profile repository and profile path are accessible publicly. An owner must approve a visibility change if public display is desired.
- Inventory status describes what was accessible during this review and should be refreshed as repositories gain implementation.
