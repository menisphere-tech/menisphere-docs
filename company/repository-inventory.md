# GitHub Repository Inventory

*Review date: 2026-12-09*  
*Status: Working inventory based on repository metadata and README availability during the organization improvement review. This is not a statement of release readiness.*

This page describes the currently visible Menisphere Technologies repository structure. Repository purpose and implementation status should be rechecked as projects evolve.

## Company and shared resources

| Repository | Visibility | Observed purpose / status |
|---|---|---|
| [\.github](https://github.com/menisphere-tech/.github) | Private | Organization profile and GitHub configuration. The profile README is maintained in `profile/README.md`; public display requires the repository to be public. |
| [menisphere-docs](https://github.com/menisphere-tech/menisphere-docs) | Public | Company, product, brand, policy, and developer documentation. |
| [Menisphere.tech](https://github.com/menisphere-tech/Menisphere.tech) | Private | Company website implementation. The repository overview does not assert a specific framework or deployment target. |
| [menisphere-design](https://github.com/menisphere-tech/menisphere-design) | Public | Empty at review time; reserved for approved design and brand assets. |
| [menisphere-infra](https://github.com/menisphere-tech/menisphere-infra) | Public | Empty at review time; reserved for infrastructure and DevOps code. |

## GenKrishi product

| Repository | Visibility | Observed purpose / status |
|---|---|---|
| [Genkrishi_app](https://github.com/menisphere-tech/Genkrishi_app) | Private | Inspected Expo / React Native application with an embedded Express server and product integrations. Maintained as a monorepo for now. |
| [Genkrishi](https://github.com/menisphere-tech/Genkrishi) | Private | Empty at review time; exact scope and relationship to Genkrishi_app remain unverified. |
| [menisphere-web](https://github.com/menisphere-tech/menisphere-web) | Public | Empty at review time; reserved for web application work. The company website repository is separate. |
| [menisphere-mobile](https://github.com/menisphere-tech/menisphere-mobile) | Public | Empty at review time; reserved for mobile work. The inspected mobile implementation currently resides in Genkrishi_app. |
| [menisphere-api](https://github.com/menisphere-tech/menisphere-api) | Public | Empty at review time; reserved for independently scoped API services. |
| [menisphere-ai](https://github.com/menisphere-tech/menisphere-ai) | Public | Empty at review time; reserved for AI/ML components. Existing AI integrations were observed in Genkrishi_app. |

## Architecture notes

- Keep the current Genkrishi application monorepo intact until service boundaries and a migration plan are agreed.
- Avoid copying the same implementation into the empty repositories.
- Before activating a reserved repository, define its owner, scope, dependencies, deployment boundary, and relationship to existing code.
- Repositories should be archived only after ownership, dependencies, and history have been reviewed and the owner has approved the action.
- Do not create or publish credentials, production configuration, or private user data in these repositories.

## Recommended next decisions

1. Confirm whether the private `.github` repository should be made public so GitHub can display the organization profile.
2. Confirm the intended purpose of the private `Genkrishi` repository.
3. Decide whether the empty public repositories should remain as roadmap placeholders or be initialized only when implementation begins.
4. Add accurate repository descriptions and topics through GitHub repository settings; the current connected action supports file changes but not repository metadata edits.
