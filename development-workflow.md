# Development Workflow

This document outlines our end-to-end development process, combining Git strategies, CI/CD pipelines, and deployment rules.

## 1. Branching Strategy

### Branch Naming Convention

All branches must follow this naming convention:

` <type>/#<ticketNum>-<short-description>`

**Types:**
- `feat`: New features
- `fix`: Bug fixes
- `doc`: Documentation changes
- `chore`: Maintenance tasks

**Example:**
- `feat/#42-add-bluetooth-support`
- `fix/#12-resolve-memory-leak`

## 2. Project Workflows & Pipelines

### A. Firmware, Backend & Mobile App
**Projects**: `node-firmware`, `hub-firmware`, `backend`, `mobile-app`

#### Git Strategy
This workflow is a simplified version of Git Flow tailored for our projects.

*   **`master`**: Stable branch. Code here MUST be valid and ready to be deployed to production or ready to be flashed on hardware (Arduino) for `hub-firmware` and `node-firmware`.
*   **`develop`**: Main integration branch for ongoing development.
*   **`feat/...`**: Feature branches created from `develop` and merged back into `develop`.

<img src="img/git-flow.png" alt="Git Flow" />

#### CI/CD Pipeline & Deployment

```
1. Develop on a feature branch
   ↓
2. Push to GitLab
   ↓
3. Create a Merge Request
   ↓
4. CI Pipeline runs automatically:
   - Build
   - Test
   - Others (Sonar, Lint, Preparation, etc.)
   ↓
5. Code review + test results
   ↓
6. Merge into develop
   ↓
7. Full pipeline runs:
   - All previous steps
   - Deploy to master (automatic)
   ↓
8. Tests on dev environment (master)

--- STOP HERE for `hub-firmware` and `node-firmware` ---

    ↓
9. Create a tag
    ↓
10. Deploy to prod (automatic)
```

**Pipeline Visualization:**
<img src="img/ci-cd.png" alt="CI/CD Pipeline" />

**Deployment Environments:**

| Environment | Trigger Branch | Deployment Type |
|-------------|----------------|-----------------|
| **dev**     | `master`       | Automatic       |
| **prod**    | `tags`         | Tag             |

### B. Documentation & CI/CD Common
**Projects**: `documentation`, `cicd-common`

#### Git Strategy
A simplified flow for maintenance.

*   **`master`**: Stable branch.
*   **`doc/...`** (or `feat`/`fix`): Updates created from `master` and merged back into `master`.

<img src="img/git-flow-doc-cicd.png" alt="Git Flow" />

#### Pipeline

```
1. Develop on a branch
   ↓
2. Push to GitLab
   ↓
3. Create a Merge Request
   ↓
4. Code review
   ↓
5. Merge into master
```

## 3. Code Review & Merge Policy

### Review Process
- **Reviewer**: It is advisable to tag a reviewer. Webhooks notify the team on Discord.
- **Discussions**: All discussion threads must be resolved before approval.
- **CI/CD**: The merge pipeline must pass successfully.

### Merge Strategy
- **Squash Commits**: Encouraged to keep the history clean.
- **Fast-Forward Merge**: Enforced to maintain a linear history without merge commits.
