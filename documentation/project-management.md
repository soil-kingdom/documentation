# Project Management

## Methodology

We adhere to the **ScrumBan** methodology, a hybrid approach combining the structure of Scrum with the workflow visualization of Kanban.

## Sprints and Milestones

Our development cycle is organized into **4-week sprints**. We use GitLab **Milestones** to plan and track the progress of each sprint.

### Sprint Schedule

- **Sprint-26.1**: Jan 20, 2026 – Feb 6, 2026
- **Sprint-26.2**: Mar 9, 2026 – Apr 3, 2026
- **Sprint-26.3**: May 4, 2026 – May 29, 2026

## Kanban Workflow

We use a GitLab Board to visualize and manage our tasks through the following columns:

1. **Open**  
   The backlog of all identified issues that have not yet been prioritized or assigned to a sprint.

2. **To Do**  
   Issues selected for the current sprint. These are ready to be picked up by a developer.

3. **Doing**  
   Tasks actively being worked on.

4. **To Review**  
   Tasks that are awaiting code review (Merge Request) or validation.

5. **Closed**  
   Completed and verified tasks.

## Issue Labeling and Projects

Every issue on the Kanban board must be categorized using labels to indicate the type of work and using the project indicating the associated repository. 

**Labels:**

- `feat`: Implementation of a new feature.
- `fix`: Resolution of a bug or defect.
- `doc`: Additions or updates to documentation.
- `devops`: Tasks related to CI/CD, infrastructure, or tooling.

**Projects:**

- `documentation`
- `backend`
- `node firmware`
- `hub firmware`
- `mobile app`
- `cicd common`