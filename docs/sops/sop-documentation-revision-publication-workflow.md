# Documentation Revision and Publication Workflow
| **Document ID:** SOP-doc-revision-publication-001 | **Version:** 2.0 | **Last Updated:** December 2026 | **Status:** Draft |


## Purpose

This document instructs how technical writers should approach the documentation lifecycle, beginning with revision to publication.

## Tools Used

| Tool | Purpose |
| --- | --- |
| Jira | Task tracking and revision requirements |
| VS Code | Markdown editing and preview |
| GitHub Desktop | Reviewing and committing changes |
| GitHub | Version control and publication |
| Confluence | Knowledge base and content organization |

## Scope

This document will cover:
- Creating a Jira ticket
- Defining the audience, objectives, scope, and acceptance criteria
- Reviewing the document for gaps and discrepancies
- Revising the markdown file on VS Code or a similar editor
- Previewing headings, tables, callouts, and links
- Applying own QA checklist
- Reviewing the file changes in Github desktop
- Committing and pushing the revision
- Verify the published document

## Workflow Diagram

```mermaid
flowchart TD
    A([Revision requested]) --> B[Create Jira ticket]
    B --> C[Review existing documentation]
    C --> D[Revise document]
    D --> E[Conduct QA review]
    E --> F{Meets acceptance criteria?}
    F -->|No| D
    F -->|Yes| G[Review changes and commit]
    G --> H[Push to GitHub]
    H --> I[Verify published document]
    I --> J{Rendering correct?}
    J -->|No| D
    J -->|Yes| K[Update Confluence]
    K --> L[Close Jira ticket]
    L --> M([End])
```

## Example Documentation Request

The existing Network Password Reset SOP requires
revision to improve procedural clarity, troubleshooting
guidance, and consistency.

### Acceptance Criteria

- Instructions follow a logical sequence.
- Password reset and verification steps are clear.
- Troubleshooting and escalation paths are documented.
- Related documentation links work.
- The workflow diagram reflects the written procedure.

## 1. Create a Documentation Ticket

1. Create a task in Jira.
2. Identify the document requiring revision.
3. Describe the reason for the revision.
4. Define the scope and acceptance criteria.
5. Set the ticket status to In Progress.

## 2. Review Existing Documentation

Review the document for:

- Missing or outdated information.
- Inconsistent terminology.
- Unclear procedural steps.
- Broken links.
- Discrepancies between diagrams and instructions.

## 3. Revise the Document

1. Open the Markdown file in VS Code.
2. Make the required revisions.
3. Update any affected diagrams and references.
4. Preview the document.
5. Update the document metadata and revision history.

## 4. Conduct Quality Assurance

Review the revised document against the
[Documentation QA Checklist](../process/doc-qa-checklist.md).

Confirm that the acceptance criteria defined in
the Jira ticket have been met.

## 5. Commit and Publish

1. Open GitHub Desktop.
2. Review the changes made to the document.
3. Enter a descriptive commit message.
4. Commit the changes.
5. Push the commit to GitHub.
6. Open the published document on GitHub.
7. Verify that headings, links, tables, and
   diagrams render correctly.

## 6. Update Confluence and Close the Ticket

1. Update the corresponding Confluence page.
2. Verify that the page reflects the published revision.
3. Add a link to the revised GitHub document in Jira.
4. Record the completed changes.
5. Close the Jira ticket.

## Completion Criteria

- All acceptance criteria have been met.
- The revised document renders correctly.
- Document metadata and revision history are current.
- The corresponding Confluence page is updated.
- The Jira ticket is closed.

## Related Documentation

- [Documentation QA Checklist](../process/doc-qa-checklist.md)
- [Style Guide](../process/style-guide.md)
- [Network Password Reset SOP](./sop-password-reset.md)