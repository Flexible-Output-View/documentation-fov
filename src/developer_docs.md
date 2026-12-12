# Developer Documentation

Welcome to the FOV Developer Documentation! This section provides comprehensive technical information for developers and contributors working on the project, covering web stack architecture, frontend/backend specifications, deployment protocols, and custom OBS integration modules.

---

## Table of Contents

* **[Testing Policy](./testing_policy.md)**
  What we test, how, the coverage we aim for, and our test conventions.

* **[Code Quality Measurements](./code_quality.md)**
  Quality measured at the start and at the end, the rules we apply, and our technical debt.

* **[Input Validation and Error Handling](./input_validation.md)**
  The data FOV receives from outside, how it is checked, and what happens when it is invalid.

* **[Resilience](./resilience.md)**
  How FOV behaves when something breaks: anticipated failures, dependency outages, scenarios we ran on purpose, and logs.

* **[Reproducibility Test](./reproducibility_test.md)**
  A person outside the project installed FOV by following our documentation: how long it took, where they got stuck, and what we fixed.

* **[FOV Web Documentation](./docs-web/index.html)**
  Technical specifications, architecture, and deployment procedures for the Angular frontend and Node.js backend infrastructure.
  * [Frontend Documentation](./docs-web/docs-frontend/index.html)
  * [Backend Documentation](./docs-web/docs-backend/index.html)
    * [Architecture](./docs-web/docs-backend/ARCHITECTURE.md)
    * [Development Guide](./docs-web/docs-backend/DEVELOPMENT.md)
    * [Deployment](./docs-web/docs-backend/DEPLOYMENT.md)
    * [API Testing](./docs-web/docs-backend/API-TESTING.md)
    * [Security](./docs-web/docs-backend/SECURITY.md)
    * [Diagrams](./docs-web/docs-backend/DIAGRAMS.md)
    * [QA Checklist](./docs-web/docs-backend/QA-CHECKLIST.md)
    * [QA Setup Summary](./docs-web/docs-backend/QA_SETUP_SUMMARY.md)
    * [Quick Reference](./docs-web/docs-backend/QUICK_REFERENCE.md)
    * [Changelog](./docs-web/docs-backend/CHANGELOG.md)
  * [Running the Tests](./docs-web/running_tests.md)
  * [Continuous Integration](./docs-web/continuous_integration.md)
  * [Deploying with docker](./docs-web/deploy_aio.md)

* **[FOV Software Documentation](./docs-obs/index.html)**
  Source code guidelines, building instructions, CI workflows, and core architecture for the custom OBS Studio integration.
  * [Building FOV Software](./docs-obs/building.md)
  * [Architecture](./docs-obs/architecture.md)
  * [Continuous Integration](./docs-obs/continuous_integration.md)

---

> [!NOTE]
> **Looking to broadcast?** If you are a content creator trying to set up your stream rather than develop the platform, please head over to the [User Guide](./user_guide.md) instead.
