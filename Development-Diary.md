#Dev Diary - 27th October, 2016

***

First of all, let us introduce ourselves. As you could read on the home page of the wiki we are an small group of Students from UCA (Universidad de Cádiz) who are doing this modest game as a project for a subject called DSS(Software System's Design).

###What we want to do?

Well... That's a good question, our main idea is to do a text adventure strongly inspired by Zork and other text adventures. The main idea is that you, as the player, have to travel a maze and fight a monster in each room util you find the exit of it. 

###What we have done until now?

We have some kind of sketch of a class diagram with the clasess of the game, functionality, methods and class variables of each one.

###What we will do to the next update?

We will port that sketch to formal UML and on that process we will partially correct the desing of the classes. And also we will add a few more requirements as soon as we delimit some game design aspects.


To conclude, **remember that this is a development diary, don't take everything that is write here as a fact. We would change the most things written here.** See you on the next update!

#Dev Diary - 9th November, 2016

***

Hello world! It's been a week since the last (and the first) update. Well,in design terms this week has been decisive, because we realised of how important the main loop of the game is. To shed some light on the topic, the structure of the main loop is the following:

1. Seek for player position on the map
2. Obtain room information
3. Show options
4. Read player input
5. Process action
6. If(PlayerDead)-> GAME OVER
   else Go to **1**

##What have we done?

In addition to the aforementioned, we have thought about design principles, and we realised that our design do not accomplish **SRP** (Single Responsability Principle) principle. *What does it means?* Well... The "Game" class had more than an unique responsability so we have refactored the class structucture and we have changed a few names, added some classes and changed responsabilities and methods. Take a look of it **[here](https://github.com/avleze/TextAdventures/wiki/Classes)**. Changing that we realised of we accomplished the other principles, **ISP**(Interface Segregation Principle), **OCP**(Open-Closed Principle), **LSP**(Liskov Substitution Principle), **DIP**(Dependenci Inversion Principle).

1. **ISP**: We accomplished ISP, because of interfaces like **OutputHandler**, client could use any of it children classes either-or.
2. **OCP**: We accomplished OCP, because of classes like **Action** are opened to extensions but closed to modifications
3. **LSP**: We accomplished LSP

Also, focusing on design we have added a new page to the wiki with Uses Cases and its description. You could take a look of it **[here](https://github.com/avleze/TextAdventures/wiki/Uses-Cases)**.

In addition to changing the design we thought about adding a main menu with several functions. (New Game, Continue Game and Exit). For more information, take a look to the use cases page and requirements page.

To conclude, **remember that this is a development diary, don't take everything that is write here as a fact. We would change the most things written here.** See you on the next update!

#Dev Diary - 1st December, 2016
***

Hey! Welcome to the third update! I'm almost getting used to do this posts. It's been a few weeks since the last update and a lot of things change in this time. Now we are focused on the construction of the system or in other words the **implementation**.

##What have we done?

Well, first of all and the most important thing is to check the classes diagram **[here](https://github.com/avleze/TextAdventures/wiki/UML)**. The classes diagram have changed a lot since the last update.

At this moment, the packages **es.uca.output**, **es.uca.player**, **es.uca.item** are implemented. We will implement the rest of the package for the next update, anyway we will talk about that later.

We add another type of item **ArmorItem** that will reflect the armor that the player could have. This armors items will be pickable on the rooms.

We **update** the pictures and descriptions od every class in the wiki page. Go check it **[here](https://github.com/avleze/TextAdventures/wiki/Classes)**.

Also, now, you could **load any map** that you want from an XML file! Imagine that you are boored of the default maps, now, you could create your own map an load it from an XML file.

##What we will do for the next updates?

Well, currently we are working in mocking the classes, to make **unitary tests**. And also in some **DB system** to store the game(Map).

As aforementioned, we will implement the remaining packages for the next updates.

As every week we are still developing the **GUI** for console output, this will not be available until almost the last update. :(

Also, we are working on a **turn-based BattleSystem** with diferent types of behaviours for enemies.


To conclude, **remember that this is a development diary, don't take everything that is write here as a fact. We would change the most things written here.** See you on the next update!