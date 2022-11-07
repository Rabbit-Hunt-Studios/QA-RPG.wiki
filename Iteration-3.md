## Goal

- Create a shop page where users can purchase question templates, import question into the application, and update the report and commend system.

----

## Features

- Question templates are available in the shop page that user can enter and buy it.
- User can only used question templates to create the question.
- A 1-to-1 report or commend system.

----

## Milestone

- User can purchase question templates that is available in the shop page.
- Each player can report or commend only 1 time for each question.

----

## Tasks
[Task Board for Iteration 3](https://trello.com/b/Fg7VSDhv/iteration3)

1. Implement the shop page.
    - The shop's category should be divided (items, upgrade, templates).
    - Question templates are shown in the shop page.
    - Player can use in-game currency to buy question templates from the shop.
2. Add the question templates.
    - User can only create question through the template.
    - Amount of template a player owns is saved correctly.
3. Add a question into the application using the API Server.
4. Implement the report and commend system.
    - Players can either report or commend questions for each question. 
    - If the question have certain amount of reports. The question will be disabled.
    - If the question have certain amount of commends. The owner of the questions will get rewarded in-game currency.
5. Implement the game data.
    - Create a dummy account that will own the base game's questions.
5. Write more unit tests.
6. Add CSS Styling.

----

## Acceptance Criteria

- Base game contains questions in database and is ready to be used.
- Report and commend systems are completely implemented and worked properly.
- Players can now only create questions through templates.
- Player now have inventories that can store templates they currently own.


----

## Retrospective

### What went right?
- We identified a problem in the battle page and solved the problem quite quickly and effectively.

### What went wrong?
- We had to move unittest task to the next iteration due to exceeding the time frame.

### What did we learn?
- We have to be more careful when pushing work and checking before approving a merge.
