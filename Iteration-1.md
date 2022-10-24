## Goal

Implement the base game which has randomized questions for the user to answer. The user has fixed lives that are subtracted every time the user answers a question wrong.

----

## Features

- Display the details of the menu, dungeon and battle pages.
- Users face a randomized event after users take an action in the dungeon.
- Users choose the choices and fight a monster.
- Each user lose a lives whether they answer a question not correctly.

----

## Milestone

- The game display the dungeon page and button that allows a user to take an action.
- The game display the battle system and dungeon action system.
 
----

## Tasks
[Task Board for Iteration 1](https://trello.com/b/dBJc9lKF/iteration1)
1. Create a QA-RPG Application with question and choice model classes. 
2. Find a website to pull questions from and put into the game. 
3. Implement the view for the home page. 
    - Add a dungeon button to enter the dungeon.
4. Implement the dungeon page.
    - Display the Player's current lives.
    - Player can choose between escape or continue to move forward in the dungeon.
        - If player chooses to escape, the player will either encounter a question or exit the dungeon.
        - If player chooses to walk forward, the player will find nothing or faced a randomized question.
    - Update the text based on event to pages. 
5. Implement the battle page.
    - Add an options for questions.
    - Add a submit button for players to submit their answer.
    - Add a flee(run away) button to escape the battle.
    - If the player answers question incorrectly, the player health is deducted
6. Implement the admin page. 
7. Write Unit Tests 
8. Add CSS Styling. 

----

## Acceptance Criteria

- The base applications are running without any risk.
- All of the features are implemented and worked smoothly.
- Everything on ``iteration1``  should be completed and be implemented.

----

## Retrospective

### What went right?
- Despite the setback that we mentioned in what went wrong, we got to work quick and solved the problem with a new plan.

### What went wrong?
- Our decision in dividing up the work for this iteration was quite poor. Due to this, work was delayed and we had to plan everything again wasting even more time.

### What did we learn?
- The main takeaway is to use a better method of dividing the work in a iteration. We also learned how to use tailwind CSS framework for future iterations. 


