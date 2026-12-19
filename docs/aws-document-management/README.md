# Who can change the manual?

**Collaborative document management with AWS CodeCommit and IAM**  
Liang-Hu Shieh · Montgomery College · NWIT 105 · Fall 2026

In my work as a writer, I’ve spent a lot of time thinking about how to make instructions easy to follow. For this project, I wanted to look at what happens after I hand over a document. Who can change it? If a step changes, how would another person find the earlier version?

I built a small proof of concept for a fictional bank’s documentation team. Using the AWS Management Console, I tested whether two people could read the same guide while only one could save changes to it. **The editor’s change went through. The viewer could open the edit screen, but CodeCommit rejected the save.**

## What the team needed

Imagine a support employee following a troubleshooting guide and noticing an outdated step. The employee needs to read the current procedure, an editor needs to correct it, and a colleague needs to review what changed.

| Requirement | Design choice | How I checked it |
| --- | --- | --- |
| Give staff a common place to find documents | Store sample Markdown files in one CodeCommit repository | Opened the repository and located the guide and SOP |
| Limit who can publish edits | Assign different IAM permissions to two test users | Attempted to save changes to the same guide with each user |
| Keep earlier revisions available for review | Save changes as commits on `main` | Reviewed commit IDs, messages and author labels in the history |

## What I built

I wrote two sample documents in Markdown using VS Code and added them to the `Collaborative-Workspace` repository. The files were `SOP.md` and `User-guide.md`. I used the AWS console for the changes and tests shown here.

![The CodeCommit file list includes SOP.md and User-guide.md](images/files.jpg)

I used AWS Identity and Access Management (IAM) to assign each test user an AWS-managed policy. The editor had `AWSCodeCommitPowerUser`. The viewer had `AWSCodeCommitReadOnly`. These were convenient for a classroom demonstration. A real deployment would need a review of the specific permissions each person needs.

## What happened when I tested the same file twice?

### 1. Editor test

I opened `User-guide.md` as `doc-editor`, made an edit and saved it. CodeCommit confirmed the change on `main`.

![Successful commit of User-guide.md to main](images/editor-commit.jpg)

### 2. Viewer test

I opened the guide as `doc-viewer` and attempted to save a change with the message “Edit trial.” I could reach the commit form. When I submitted it, AWS denied the `codecommit:PutFile` action. The attempted change never became a revision.

This was the most useful part of the exercise for me. If I were writing instructions for a new employee, I’d explain what to do when a correction is needed, since someone with read-only access can still get as far as the save screen.

### 3. Revision history

I checked the history to see what another team member could learn from it. The entry labeled “Header edit - testing IAM policy” gives a reviewer a useful starting point. My next message, “2nd edit,” tells them very little. For a shared manual, I’d describe the actual change in each message, such as “Clarify who approves a revised procedure.”

![Commit history for Collaborative-Workspace showing the initial files and subsequent guide edits](images/history.jpg)

## What I would change next

- **Add a correction workflow.** Give readers a way to flag a problem and route it to the person responsible for that document.
- **Distinguish a saved edit from an approved procedure.** The demonstration recorded changes directly on `main`. I’d add a review step before publishing a revised procedure.
- **Test recovery.** I reviewed the history. A separate test would show whether an editor can restore a known good revision and verify the result.
- **Check the fit for writers.** This workflow suits a team that wants a record of discrete changes. It does not provide simultaneous, live editing in the same document.

## Scope

This was an individual course project using sample content. The screenshots come from the AWS demonstration. This GitHub page documents the work and its limits. I have omitted account-specific console details.
