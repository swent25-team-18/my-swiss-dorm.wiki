Welcome to the my-swiss-dorm wiki!

## Design
Here is a link to our application's [figma](https://www.figma.com/design/XbtLYdmVy6eMZRafkgtyAX/MySwissDorm?m=auto&t=hZvRKo6cEr5kbGtE-6)

## Architecture Diagram
Here is a link to our application's [Architecture Diagram](https://excalidraw.com/#json=tGFIp-U_D3D1qKq9SjxSk,JuP24SaDcuhmalJb-UpGqw)

## Flow in offline mode
When a user uses the app offline, he has limited access to app features. He can still see all listings and reviews last loaded on his device. He can also modify all possible aspects of him profile or settings, going from his personal information to app settings like dark mode or blocked users and bookmarked listings.


## Collaboration conventions
### Branch names
Branch names should follow one of these two patterns:
* Personal branch: `<initials>/<branch-purpose>` (e.g. `mb/ci-nested-fix`)
* Shared branch: `<type>/<branch-purpose>` (e.g. `feature/direct-messages`)

### Commit message
A usual commit message should follow the [conventional commits style](https://www.conventionalcommits.org/en/v1.0.0/).

### Code review
* Each pull request must be reviewed by at least one teammate and the Scrum Master ensures reviews are performed promptly.
* The discussion about the pull request must be done using the github environment, in order to facilitate the review process.
* For new features, confirm that design patterns are applied correctly and that integration issues are addressed.
* For modifications to existing code, the motivation should be clear even weeks later.
* A simple "LGTM" is acceptable only for small, trivial fixes.
* Broken code should not be merged to the main branch

### Communication protocol
* Daily communication will occur through the team's messaging channel
* For merge conflicts or complex issues:
    * 1. Attempt resolution in the pull request discussion
    * 2. If unresolved, escalate to a short synchronous meeting
    * 3. If still blocked, escalate to the Scrum Master

## Collaboration organization
### Team meetings
Held twice per week on Mondays from 17:00 and on Wednesdays from 15:00

### Role Rotation
Roles rotation will take place as described in this [document](https://docs.google.com/spreadsheets/d/1zly0gbEKon8gDB5dBRPBrb0S1m_LGPXk0TetfwWitUQ/edit?usp=sharing)

### Time budget
For the moment, we will use the suggested time allocation described [here](https://github.com/swent-epfl/public/tree/main/project/README.md#m1-and-m2).

### Risk Planning
* Identified:
    * For few weeks, some of us will have impediments, which may limit the flexibility of organizing team meetings.
* Anticipated:
    * The push notifications and the geolocalisation implementation is not a familiar mecanism for us.