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
