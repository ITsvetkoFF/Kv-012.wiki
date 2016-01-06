# Requirements for templates

## Tests

Table view for Test Cases.

Table view for steps.

Ability to change appearance of the table due to user's preferences (filters, information)

Test Case consists of:
* id (auto-assigned)
* name 
* short description
* steps
* file download
* owner
* auto / non-auto
* last run
* preconditions
* date
* sprint info
* category
* priority
* reference to JIRA (desirable)

## Runs

Table view for Test Runs 

Creation of a new Test Run must have info about suite, case, environment and build.

Test Run has status bar for every step.

Should be implemented links to the issues.

Auto-assigned status at the finish (passed | failed | blocked)

## Issues

Table view for Issues.

## Reports

Ability to make a custom report

## Team 

Ability to 
* see sorted by name users
* hilight current user row
* quick access to Trello url of user
* simple filtering and search
* add new user, ng form validation
* remove user
* edit only role of user
* refresh page with trello
* synchronization with trello
* offline reading users from DB

Consists of 
* main table
* panel with details, content change by click on some user