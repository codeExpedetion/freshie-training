# Medium Project: Team workspace manager

Build a workspace where a small fictional team organizes projects and tasks.

**Suggested time:** 2–3 weeks  
**Suggested roles:** Workspace owner, member, viewer

## Core user flows

- A workspace owner creates a workspace and invites sample members.
- Members create projects and tasks with title, description, status, priority, assignee, and due date.
- A task can move through a defined status flow, and its history records who changed it and when.
- Members can search and filter tasks by status, assignee, or due date.
- Viewers can read project information but cannot make changes.

## Minimum requirements

- Define workspace, membership, project, task, and activity entities with clear relationships.
- Enforce access on the server for every read and write operation.
- Validate dates and status transitions; reject updates to projects outside the current workspace.
- Show list, detail, create, and edit views with loading, empty, and error states.
- Add tests for role permissions, status transitions, and workspace boundaries.
- Provide deterministic seed data and explain how a reviewer can use each role.

## Suggested milestones

1. Projects and tasks with sample data.
2. Workspace membership and role checks.
3. Search, filters, and activity history.
4. Tests, accessible UI, and setup documentation.

## Stretch ideas

Task comments, labels, a kanban view, CSV export, or a mock notification when a task is assigned. Keep the first version focused on one workspace experience.
