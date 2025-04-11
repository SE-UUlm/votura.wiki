# Team Management

## Roles

| Member | 1\. Role | Area of ​​responsibility | 2\. Role | Area of ​​responsibility |
|--------|----------|--------------------------|----------|--------------------------|
| @araschke | Stakeholder| Requirements | \- | \- |
| @dsiev| Developer | Platform | \- | \- |
| @JKortmann | Scrum Master | Facilitates the Scrum process, sprint planning and ensuring the team follows Agile principles. | Developer | Cryptographic infrastructure |
| @shoffma| Developer | Cryptographic infrastructure | \- | \- |
| @ThorbenCarl | Product Owner | Backlog and requirement management, extern communication, Meeting organizer | Developer | Infrastructure/GitHub, CI/CD & Testing, Frontend |

## Meetings

- It starts on time, there is no waiting for missing ones.
- If you cannot attend the meeting, you need to cancel the calendar entry.
- Responsibility for organizing, providing the links for meetings lies with @tfw84, unless otherwise agreed.
- Every Meeting needs a report. The reports should be written quickly on the same day so that the tasks and findings are documented for everyone.

TODO: Where to store meeting reports?

### Dev Meetings

> Meetings will be held via the Discord server.

- **SE-P: Daily**
  - Each participant answers the following questions in a maximum of three minutes:
    - What have I done since the last Daily?
    - What do I plan to do before the next Daily?
    - What hindered/stopped me from working?
  - There will be no big discussions about the topics raised in the Daily. It can be noted that there is a need for further discussion there. Separate appointments are then planned for this or must be agreed with the relevant people.
  - Daily meetings are not documented.
  - dates see calendar
- **SE-P: Technical**
  - Only developers who are required must take part in the technical meeting.
  - The standard appointment with all developers is after the daily, depending on the situation, further meetings will be arranged.
  - During these appointments, specific topics, questions, or problems are discussed.
  - For a transparent overview of the topics to be discussed, these are entered into the meeting report in advance.
  - dates see calendar

### Stakeholder Meetings

> Stakeholder Meetings are held in present at the University of Ulm.

- @ThorbenCarl moderated by the innovations and changes since the last stakeholder meeting.
- Opportunity for consultations with stakeholders.
- dates see calendar

### Communication

Textual communication with stakeholders and devs via Mattermost.

## Documentation

All documentation required for the internal use: meeting reports, definition of our workflow, ... takes place in this GitHub Wiki.
All documentation that is important for the users belongs in the sphinx documentation.

### Requirements

| MUST | SHOULD | MAY |
|------|--------|-----|
| MUST (NOT) = SHALL (NOT) = REQUIRED | SHOULD (NOT) = RECOMMENDED | MAY = OPTIONAL |
| All REQ level `MUST` **must** be fulfilled for a positive stakeholder acceptance test. | All REQ level `SHOULD` **need not** be fulfilled for a positive stakeholder acceptance test. | All REQ level `MAY` **need not** be fulfilled for a positive stakeholder acceptance test. |

The keywords “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED” “MAY” and “OPTIONAL” in this project are to be interpreted as described in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

#### Workflow

1. Requirements are created and defined by @araschke. (issue type = "Req”, status to “REQ: Draft” and the REQ level to MUST, SHOULD or MAY)
2. All new requirements will be discussed and changed in the next Stakeholder meeting. If the requirement is approved by the developers, the status is set to “REQ: Approved”.
3. If a requirement is fulfilled, the status is set to “REQ: Finished”.

### Meeting Reports

Required content compare to the section “Meetings” from above and compare to “Meeting Report” Template.

## Sprint

### Main properties of our sprints

- Is split into phases:
 - Planning
 - Execution & Review
 - Retrospective
- Follow the closed window rule

### Sprint phases

#### Planning

##### Backlog Refinement

- **Responsibility**: Product Owner
- **Method**: Individual work or collaborative meeting
- **Description**: The Product Owner reviews and refines the Product Backlog to ensure that the items are well-defined and prioritized according to business value and dependencies.

##### Sprint Planning Meeting

- **Responsibility**: Scrum Team
- **Method**: Collaborative meeting, Planning Poker
- **Description**: The entire team collaborates to estimate and select the highest-priority items from the Product Backlog to move to the Sprint Backlog. The team discusses the work required to complete each item.

#### Execution

##### Daily Meeting (according to calendar)

- See above

##### Code Review

- **Responsibility**: Developer
- **Method**: Code conventions & how to review guidelines
- **Description**: Following the listed methods, each developer should look for open review before beginning new development tasks in order to keep the product progressing.

##### Implementation

##### Documentation

- **Responsibility**: Developer
- **Method**: See above
- **Description**: After implementing or refactoring features, the developer must write corresponding documentations following the listed methods.

##### Testing

- **Responsibility**: Developer
- **Method**: Code conventions & how to test guidelines
- **Description**: After implementing or refactoring features, the developer must write corresponding tests following the listed methods.

#### Review

##### Review Meeting

- **Responsibility**: Development Team, Scrum Master, Product Owner, Customer
- **Method**: Collaborative demo and feedback meeting
- **Description**: At the end of the sprint, the Scrum Team presents the completed work to stakeholders. This includes a demo of the working software, discussion of what was accomplished, and gathering feedback that could influence future sprints.

#### Retrospective

##### Retrospective Meeting

- **Responsibility**: Development Team, Scrum Master
- **Method**: Collaborative meeting
- **Description**: The Scrum Team reflects on the sprint to discuss what went well, what didn’t, and how processes can be improved in the next sprint. The team agrees on actionable steps for improvement and incorporates these into their workflow.

## Guidelines

### Closed window rule

The Closed Window Rule in agile software development refers to the principle that once a sprint or iteration begins, the scope of work (or the “window”) for that sprint is closed and cannot be altered. This means that no new features, changes, or tasks should be introduced during the sprint. The focus is on completing the agreed-upon work within the sprint, maintaining stability and predictability. Any new requests or changes are deferred to be considered for the next sprint, helping the team stay focused and avoid scope creep.

Regarding bugs: If a bug is so severe that it breaks certain parts of the production instance, the development team may decide to introduce it to the scope of the current sprint. It is important to reconsider the shift in workforce available and take appropriate action, not breaking the current sprint.

### How to Issue Estimation (Weight)

Traditionally, software development teams used to estimate issues/stories in a time related format like hours, days, or even weeks. However, many agile working teams have transitioned to using so-called "issue/story points". They not only take into account the time needed to accomplish the issue/task, but also incorporate the work complexity and risk or uncertainty. It's a rather subjective measure that can adapt over time, helping the team to understand how much they can achieve in a given period of time.

It is important to not misuse the issue/story points for judging people or their work, assigning detailed timelines and resources, or even mistake them as a measure of productivity.

In order to provide a framework for issue/story estimation we will be using planning poker with an adapted Fibonacci sequence (0, 0.5, 1, 2, 3, 5, 8, 13, 20).

### How to Development

- Review first, development second
- If there is an issue/story in development with open subtasks, do them prior to a new issue/story.
- Pick new issues/stories to work on by priority.
- Bugs have the highest priority.
- Respect the code conventions.
- Assign yourself to the issue/story you are working on.
- If the story you are working on has subtask: Create a branch for this story and then merge each subtask branch onto this branch.

### How to Review

- Are all requirements fulfilled?
- Is the code/feature tested?
- Are all pipelines running?
- Do not do code changes (even smaller ones) by yourself. The code owner should do them. Mark them in the merge request accordingly.
- Comments and requests for change regarding the code conventions are done within the merge request.
- Comments and questions about the requirements are done within the issue/story.

### Time Tracking

For the time tracking, we are using [TOGGL](https://track.toggl.com/timer). For every entry:

- **Description:** Enter a short description of what you have done. If you already have a similar entry, use the same description. Meetings start with `M:`.
- **Project:** Link to the votura project.
- **Tag:** Link the issue `#<issue-id>`, `Meeting` or `Administrativ`.

No time tracking on a pull request, only on an issue.

# Code Management

## Branching

- `main` branch
  - The `main` branch is protected. It is not permitted to push to the `main` branch; this can only be done via a merge request.
  - It is only allowed to merge from the `develop` branch into the `main` branch, not from any other branch.
  - The software versions are marked with tags on the `main` branch.
- `develop` branch
  - The `develop` branch is protected. It is not allowed to push to the `develop` branch; this can only happen via a merge request.
  - It is only allowed to merge from a `feature/*` branch into the `develop` branch, not from any other branch.
- `feature/*` branch
  - The `feature/*` branch is always created from an issue. 
  - The `feature/*` branch is named as follows: `feature/<Issue ID>-<Issue title>`
  - Alternative names are `fix/*` or `docs/*`.

Regex: `main$|develop$|(feature|fix|doc)\/\d+(-\w+)+$`

## Commit messages

Every commit message has to follow the following pattern:

Regex: `((feat|fix|debug|test|doc) #\d+: .{5,})|(MR #\d+: #\d+ .{5,})|Merge branch .*|Merge remote-tracking branch .*`
```
<type> #<Issue ID>: <description>

[optional body]

[optional footer(s)]
```

See also [www.conventionalcommits.org](https://www.conventionalcommits.org/en/v1.0.0/#specification).

Example commit message with multi-paragraph body:
```
fix #42: prevent racing of requests

Introduce a request id and a reference to latest request. Dismiss
incoming responses other than from latest request.

Remove timeouts which were used to mitigate the racing issue but are
obsolete now.
```

## Code Owner

Today no code owners are defined.

## Merge requests

- Discussions about the evaluation of the software technical implementation are held on the pull request. Discussions on the actual problem or the requirements are held on the issue.
- As long as a pull request is being worked on, it must be marked with as a Draft.
- When an issue has been implemented and tested, move the issue and the pull request from "Under Development" to "To Review".
- If I want to review the pull request, I move the issue and the pull request from "To Review" to "In Review". At the same time, I add myself as a Reviewer to the pull request.
- If the pullrequest is approved and merged, I move the pull request and issue from "In Review" to "Finished" and close the issue.
- The title of the pull request should look like: `#<issue-id> Meaningful Title`
- A pull request from the `feature/*` branch into the `develop` branch requires 1 person (authors/committers can not approve) to check and confirm the changes. If a dedicated person is requested as a reviewer, the acquired reviewer needs to approve the changes before merging (Attention: not enforced by GitHub).
- A merge request from the `develop` branch into the `main` branch requires 3 people (authors/committers can not approve) to check and confirm the changes.
- Every developer is required to check pull requests, regardless of whether they are requested to check them or not.
- A pull request can only be merged after a successful pipeline.
- A pull request can only be merged if the test coverage is above 80%. (Not active yet)
- A merge request can only be merged if the static code analysis passes. (Not active yet)
- Squash commits is disabled (to keep git blame if a different person merges the request)
- The last required approval merges the MR.

## Coding conventions

(not defined yet)

### Testing

Quality is the responsibility of the team and not of individuals. 
This means that everyone is also responsible for testing their own code. 

## Tags

### Releases

> Will be defined later. 
