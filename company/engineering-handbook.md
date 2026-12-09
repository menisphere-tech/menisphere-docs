# Menisphere Engineering Handbook

> A shared operating model for building products across Menisphere's engineering domains. This handbook describes the intended collaboration standard; it does not claim that every domain currently has a staffed team.

## 1. Company-wide engineering model

Menisphere works as a product and engineering ecosystem rather than a single-project repository.

### Domain groups

| Domain | Scope |
| --- | --- |
| AI & Research | Applied AI, model integrations, computer vision, agents, evaluation and responsible experimentation |
| Software Engineering | Web, mobile, backend services, APIs and product implementation |
| Platform & Cloud | CI/CD, developer tooling, deployment, observability, reliability and infrastructure |
| Hardware & Connected Systems | Embedded systems, IoT, sensor integration and robotics-related work |
| Product & Design | Product discovery, UX, design systems, accessibility and user research |
| Security & Trust | Secure development, privacy reviews, threat modeling and incident readiness |

### Product teams

A product team can include contributors from several domains. For example, a product may have mobile, web, API, AI, design and platform contributors working from one product roadmap while each domain maintains its technical standards.

## 2. Repository ownership

- Each repository should have a clear purpose, maintainer and contribution instructions.
- Repositories should be created when there is a real codebase, independently managed component, or meaningful collaboration boundary.
- Avoid creating empty repositories solely to make the organisation appear larger.
- Use shared libraries and services only when there is a clear reuse case and an owner.
- Keep experimental work in a clearly marked lab or prototype area until it is ready for product integration.
- Repository names should be consistent, descriptive and lowercase where practical.

## 3. GitHub teams and access

Recommended team slugs as the organisation grows:

- `ai-research`
- `software-engineering`
- `platform-engineering`
- `hardware-iot`
- `product-design`
- `security`

Grant access by least privilege. Use team-level repository permissions instead of maintaining many individual collaborator grants. Keep production secrets and deployment permissions restricted to authorized maintainers.

## 4. Standard development workflow

1. Create or update an issue describing the problem, expected outcome and acceptance criteria.
2. Assign a domain or product owner and identify dependencies.
3. Create a short-lived branch from the repository's stable default branch.
4. Make a focused change with tests and documentation where appropriate.
5. Open a pull request; link the issue and explain the implementation, testing and risks.
6. Obtain review from an appropriate code owner.
7. Pass required CI checks before merging.
8. Merge using the repository's approved strategy and update release notes when needed.

Do not use the organization-improvement branch as a permanent default branch. Stable repositories should use `main` as their default branch after their initial setup is complete.

## 5. Pull request expectations

A pull request should include:

- What changed and why.
- Related issue or work item.
- How it was tested.
- Screenshots or recordings for user-facing changes, when useful.
- Security, privacy, performance or migration considerations.
- Any follow-up work or known limitations.

Keep pull requests reviewable. Split unrelated changes into separate PRs.

## 6. Quality standards

Apply standards appropriate to the repository:

- Automated tests for critical behavior and regressions.
- Linting, formatting and type checks where supported.
- CI checks for build and test health.
- Dependency updates and vulnerability review.
- Accessible and responsive UI for user-facing products.
- API contracts and migration notes for breaking changes.
- Clear logging without secrets or unnecessary personal data.

## 7. Security and privacy

Never commit API keys, passwords, private tokens, signing keys, customer data or personal information.

- Store secrets in approved secret managers or GitHub Actions secrets.
- Use environment files only when they are excluded from version control; commit safe example files such as `.env.example`.
- Report vulnerabilities privately to the repository maintainers or designated security contact.
- Review permissions before publishing a repository or package.
- Do not publish internal infrastructure details or confidential research without approval.

## 8. Releases and production readiness

Before a production release, confirm:

- Required tests and CI checks pass.
- Version and changelog are updated when applicable.
- Configuration and migration steps are documented.
- Rollback or recovery steps are known for high-risk changes.
- Monitoring and ownership are defined for services that require ongoing operations.

## 9. Onboarding contributors

New contributors should:

1. Read the repository README and contribution guide.
2. Join the appropriate GitHub team and request only the access they need.
3. Set up the development environment using documented instructions.
4. Review architecture and coding standards.
5. Start with an issue scoped for onboarding or a small improvement.

## 10. Product and research lifecycle

Use the following lifecycle to distinguish maturity:

- **Idea** — problem and opportunity are being explored.
- **Research / Prototype** — feasibility is being tested; not a production commitment.
- **In development** — implementation is underway with an owner and acceptance criteria.
- **Beta** — limited release with known constraints and feedback collection.
- **Released** — available to its intended users with support and maintenance ownership.
- **Retired** — no longer maintained; migration or archive guidance is documented.

Do not describe a prototype or roadmap capability as released.

## 11. Decision records

Record important architecture, security, data, and product decisions in a short decision record containing:

- Context and problem.
- Options considered.
- Decision and rationale.
- Trade-offs and consequences.
- Owner and date.

## 12. Working principles

- Build for users and measurable utility.
- Collaborate across domains without obscuring ownership.
- Prefer simple, maintainable solutions over unnecessary complexity.
- Be transparent about status, risks and limitations.
- Protect users, company information and intellectual property.
- Treat documentation as part of the product.
