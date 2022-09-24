## Goal
Improve the navigation and page layout, add an end date for a poll, externalize configuration data for security and allow visitors to view results without voting.


## Features
1. A poll has an end date, users are not allowed to vote after the end date.
2. User can return to polls list from any page.
3. User can go directly to poll results page from the polls index and view results without voting.
4. If user enter URL of a poll not yet published then redirect user to polls list page.
5. Separate sensitive configuration data from code.
6. Improve appearance of web application.


## Milestone
* User can easily return to polls list from any page. Does not need to use browser "Back" button.
* If a URL of unpublished poll is entered, user is redirected to polls list page.

## Acceptance Criteria
1. Application have an end date.
2. No voting allowed after the end date.
3. User cannot navigates to a poll detail page when voting is not allowed.
4. Visitors allow to view results without voting.
5. User can easily go back to polls list from any page.
6. All unit tests in the application are passed.
7. All code committed to Gtihub on `iteration2` branch and merged into `master`.

## Retrospective Summary
* What went right: I learn more about HTML and CSS to improve app appearance.
* What went wrong: Be confused and spent a lot of time for edit view.