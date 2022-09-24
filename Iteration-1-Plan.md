## Goal
A working web app that displays poll questions, allows a visitor to select a poll question and choose from a list of responses. The number of "votes" for each choice in the selected poll question is displayed correctly.

## Features
1. Display a page showing a list of current poll questions.
2. Each poll question has a publication date (starting date) and the question is not shown before the starting date.
3. Each poll question has a link to a page displaying the question and a list of choices. A visitor can select a choice and submit a vote. His vote is recorded.
4. After voting, a visitor can see the total votes for each choice on a poll question.
5. Poll questions and choices are saved to a database.
6. Poll questions are created using the admin interface (no custom interface yet).

## Milestone
* Application displays a list of active polls and allows voting on each poll.
* Application shows total "votes" for each choice in a poll. Results are persistent across restart.

## Acceptance Criteria

1. Application displays a list of poll questions.
2. User can select a poll question, see a list of choices, select a choice, and submit his choice. His selection is counted correctly.
3. After user submits his choice, the application shows vote totals for each answer to a question.
4. All unit tests in the application are passed.
5. All navigation links work correctly.
6. Application has some CSS styling and text is easy to read.
7. Application has at least 2 interesting questions.
8. All code committed to Github on `iteration1` branch and merged into `master`.

## Retrospective Summary

* What went right: The application can vote and admin can create questions and choices.
* What went wrong: At first, I forget to work on `iteration1` branch that really important for GitHub flow.
* How to improve: Don't forget to work on a branch.