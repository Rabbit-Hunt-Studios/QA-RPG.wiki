# Tutorial

This tutorial is broken down into 2 parts. The first part is explains the basics of the game and the second part explains the navigation of pages and how each page is used.

## Game basics
To put it simply, this game is a question answering game. However, in order to make the game more interesting, we added an RPG element to it. That means the monsters are represented by monsters and by answering the question you are fighting the monster. When you defeat a monster or answer a question correctly, you earn coins or items which then can be used to upgrade your stats or create a question of your own. On the contrary, when you answer a question wrong, the monster hits you and you lose health points. If your health reaches 0, you lose consciousness and lose all coins and items you have on you.

## Game Pages

### Hub
As you can see, there are 5 options for the player to choose.
1. Dungeon : This button sends you to the item selection page where you can select items to go into the dungeons.
2. Shop : This will take you to the shops where you can buy [items](https://github.com/QA-RPG/QA-RPG/wiki/Items-list#store-items) and templates.
3. Summon : You will be taken to a template selection page where you can select a template to create a new question.
4. Profile : This will take you to your profile.
5. How to play : This will take you back to this page.

![](https://trello.com/1/cards/63787470061ddf00e66fc2b7/attachments/6378f45b3c3768009eab676d/download/Hubhub.png)

----

### Select items
On this page, players can select items to take into the dungeons though this is not required, players can choose to save the items for later. At the start of the game, you only have 3 slots to take items so choose wisely. 
- To take an item into the dungeon:
   1. click on item that you want on the left side.
   2. enter the amount that you want, the default set is 1.
   3. press select to transfer it into the dungeon inventory.
   4. when you are done, press the 'Dungeon' button to start the game.

*** This also works the other way around. You can transfer items in your dungeon inventory back to your normal inventory.

![](https://trello.com/1/cards/63787470061ddf00e66fc2b7/attachments/63787cd88c7fc10227a2ae95/download/select.png)

----

### Dungeon
In the dungeon, the player has 3 options to choose:
   1. Walk : After pressing this button, player can encounter 1 of these 3 events: nothing, a monster(question), or treasure.
   2. Exit : Player will either exit the dungeon immediately or encounter a monster(question) first.
   3. Report previous question : Reports the previous question that you saw. Also carries over from the last dungeon.
* The giant square on the left is the log which is a text that informs the player what is happening. Different color text indicates different events.
   * Red : Player loses health points.
   * Green : Player heals health points or gets damaged blocked from items.
   * Yellow : Player earns coins or finds a treasure chest.
   * Blue : Player gets an item from a monster or a treasure chest.

![](https://trello.com/1/cards/63787470061ddf00e66fc2b7/attachments/6378f460b02190063043797a/download/Dungeon3.png)

----

### Battle
On this page, players can choose to answer the question or run away from it.

- In front of each question, there is an indicator (easy, medium, and hard) telling the player approximately how much damage the question will do to the player.
- To answer a question:
  1. Choose the choice you think is correct.
  2. Then press fight and see on the next page if you answered it correctly or not.
- Additionally, in battle, you can use items. Each item has its own effect which you can see when you hover over it or visit this [page](https://github.com/QA-RPG/QA-RPG/wiki/Items-list#overview).
  1. Click on the drop-down list to select an item.
  2. Press use item to use it and activate its effects.

*** You can also choose to report the question if the question is incorrect or you think its inappropriate. <br>
*** On the other hand, you can also commend the question if you think its good.
    
![](https://trello.com/1/cards/63787470061ddf00e66fc2b7/attachments/637a147bfc722501bfcd0e48/download/Battle2.png)

----

### Shop
This is the place where player can buy items and question templates.
- To buy something:
  1. Select the item or template that you want.
  2. Enter amount that you want.
  3. Lastly, press buy and if you have enough money, the thing you bought will go into your inventory automatically.

![](https://trello.com/1/cards/63787470061ddf00e66fc2b7/attachments/6378adc588a5a300a57d5ff2/download/shop.png)

----

### Summon
Before summoning a monster, you have to choose a template. Each template is different and the '___' or blanks is where you will enter your own words. <br>

*** If you don't have any templates, you can use the tips button to go to the shop page.

![](https://trello.com/1/cards/63787470061ddf00e66fc2b7/attachments/6378abe06f8fb9054949f603/download/choose_sm.png)

After that you have to enter every field which includes:
- the blanks in the question 
- all 4 choices 
- choosing the correct choice

Once you have done this then you may summon a monster. Summoning a monster also costs 50 coins so make sure you have some coins leftover.

![](https://trello.com/1/cards/63787470061ddf00e66fc2b7/attachments/6378ac8e2daf9805253ed08a/download/summon.png)

----

### Profile
In this page, the player can see their stats(maximum health, awaken level, coins, and amount of questions the player has summoned), questions, and their items and templates owned.

* Player can claim bounty from a question by scrolling to it and clicking claim.
* Player can also press upgrade button to enter the upgrade page for increasing their stats.

![](https://trello.com/1/cards/63787470061ddf00e66fc2b7/attachments/6378adc7b1bb94061546e6cb/download/profile.png)

----

### Upgrade
On this page, players can choose to upgrade one specific stat of theirs.
   * Max HP : Increase your max health
   * Max coins gain per monster : Increase the maximum money gained from your created question.
   * Rate coins gained per monster : Increase the rate money gained from your created question.

Awakening is not guaranteed, as there is chance that it could fail. However, if it succeeds, it will:
   * Increase amount of times you can upgrade your stats.
   * Increase amount of dungeon inventory slots.

![](https://trello.com/1/cards/63787470061ddf00e66fc2b7/attachments/6378ade368c66d02936aaa4a/download/upgrade.png)

### Gameplay Tips
* Tips : A player can hold their cursor to the item to see its description.

![](https://trello.com/1/cards/63787470061ddf00e66fc2b7/attachments/6378aee62e0a4d020611af1d/download/tips.png)