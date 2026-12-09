---
description: >-
  How to contribute code, documentation and ideas to DIGIT 3.0, from finding an
  issue to getting a pull request merged
---

# Contribute

DIGIT is an open-source platform for modular, scalable and interoperable digital public service delivery. This page explains how to contribute to DIGIT 3.0. Developers, designers, researchers and public service practitioners are all welcome.

***

### Where the code lives

<table><thead><tr><th width="273.41015625">Repository</th><th>Contents</th></tr></thead><tbody><tr><td><a href="https://github.com/digitnxt/digit3">digitnxt/digit3</a></td><td>Platform services, Java libraries, tutorials and the end-to-end test suite</td></tr><tr><td><a href="https://github.com/digitnxt/digit-specs/tree/main/v3.0.0">digitnxt/digit-specs</a></td><td>OpenAPI specifications for DIGIT 3.0</td></tr><tr><td><a href="https://github.com/digitnxt/digit-client-tools">digitnxt/digit-client-tools</a></td><td>The DIGIT command-line interface (CLI) and the Go client library</td></tr><tr><td><a href="https://github.com/egovernments/DIGIT-DevOps/tree/modulith/deploy-as-code/helm/charts/digit3">egovernments/DIGIT-DevOps</a></td><td>Helm charts and deployment scripts</td></tr><tr><td><a href="https://github.com/digitnxt/license-certificate">digitnxt/license-certificate</a></td><td>The License &#x26; Permits (LnP) reference implementation</td></tr></tbody></table>

Before you start, read the relevant API Specifications and the architecture pages so that your change fits the platform's design.

***

### How to contribute

#### 1. Find an issue

Look for issues labelled `good first issue` if you are new, or browse the open issues for work that matches your skills.

#### 2. Say you are working on it

Comment on the issue to let maintainers know you would like to take it. Check first that nobody else is already working on it, to avoid duplicated effort. Discuss large changes before you start; large pull requests without prior discussion are hard to review.

#### 3. Fork and clone

Fork the repository on GitHub, then clone your fork:

```bash
git clone https://github.com/<your-github-user>/<repository>.git
```

#### 4. Create a branch

```bash
git checkout -b <your-branch-name>
```

#### 5. Make your changes

Follow the project's coding standards and style. Add or update tests so that your change is covered and nothing existing breaks; for platform services, see the end-to-end test suite. Update the documentation that describes the behaviour you changed.

#### 6. Commit and push

Write clear, descriptive commit messages, then push your branch to your fork.

#### 7. Open a pull request

Open a pull request from your branch to the upstream repository. Describe what you changed and why, and reference the related issue number.

***

### Working with maintainers

* **Communicate openly and respectfully** with maintainers and other contributors.
* **Expect feedback** and be ready to revise your contribution.
* **Keep your fork and branch up to date** with the upstream repository to minimise merge conflicts.

***

### Code of Conduct

All contributors are expected to follow the DIGIT community's [Code of Conduct](code-of-conduct.md), which is adapted from the Contributor Covenant.
