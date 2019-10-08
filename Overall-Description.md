**Directories**
* [Brief Summary of Specifications](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/Brief-Summary-of-Specifications)
* [1. Introduction](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/Introduction)
* [2. Overall Description](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/Overall-Description)
* [3. Specific Requirements](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/Specific-Requirements)
* [4. Prioritization and Release Plan](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/Prioritization-and-Release-Plan)
* [Meeting Information](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/Meeting-Information)
* [Wire Frame](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/Wire-Frame)
* [UML Use-Case Diagram](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/UML-Use-Case-Diagram)
* [UML Class Diagram](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/UML-Class-Diagram)
<hr />

# 2. Overall Description
**2.1 Product Perspective**

This project consists of two separate entities. The first is the desktop application that will be the entirety of the game. This will be playable by a local host player on a computer and will store local data such as a players character, in game user data such as unlockable ships or player progress, and preset highscores or player highscores. The second will need to be an internet portal for connecting with other players, challenging them, and saving local character data to the database for those with internet connectivity. 

The desktop app will need to have the option to connect to the internet for multiplayer capability. The internet host will need to be able to handle multiple players playing games in parallel or with each other with minimal failures, crashes, etc. This web portal will allow players who have internet connection to sync their characters to it and allow them to see their progress in game, unlockables, and will allow players to view their statuses of game play, this will include wins, player “kills”, and even leaderboard placements.

The web portal will need a database for players to store their characters. This database will store all player data and can be synced when players return to the portal and have made more progress in their games. This will be a great use for competitive online players who seek to play multiplayer more than play the offline storyline. Unfortunately the players that do not have internet will have to keep all data stored on their local device until they acquire internet connectivity. This database should only be used for tracking player progress and status not the core game or its data, that will be used by the host only.

**2.2 Product Functions**

With the desktop application, a player will be immersed in a world of classic 8bit style sprites which will simulate science fiction fueled space battles! The desktop game will be a fun and challenging adventure with multiple levels of ever increasing difficulty in the campaign/ story mode. This game can be played without an internet connection and allows players to try for high scores and discover hidden secrets.

The desktop app, when connected to the internet, will allow the player to take a space battle to other players through matchmaking. Those that have the desktop app installed can select the multiplayer option and battle other players online. The two players can connect together over an internet connection and battle for galactic supremacy! Their wins, damage, “kills”, amongst other stats, will be saved in the database for the player and their opponents to view to size up potential opponents or friends. 

The web portal will be just another way for players to connect and either make friends or rivalries. The web will allow the player to boast and brag about their earned wins while making it easy to set up private multiplayer matches to help see who is the best in the galaxy!

**2.3 User Characteristics**

There are only two types of users that will be interacting with the system: the players and the administrators. The players will be the ones who operate the desktop application and will be using the online web portal. The players will be able to play the game, in either campaign mode or multiplayer mode on the desktop application. The player will also be able to access the web portal where they can access their own and other players statuses and other game related material.

Administrators will be in charge of online activities. They will assist in errors players have with stored online data and serve as online security making sure that players who are not adhering to the online code of ethics are punished, by either suspending their accounts, or banning them if worse comes to worse. 



**2.4 Constraints**

The internet will be a constraint for features of the desktop application. Internet will be necessary for the web portal and the multiplayer function of the desktop app. The web portal will be constrained by the database storage. The database will have a limited amount of storage space so this will be an obvious constraint.

**2.5 Assumptions and Dependencies**

Since the program is run as a desktop app, we will assume that the host computer will have enough hard drive space to store the game, will have a graphics chip powerful enough to process the images, and a fast enough processor to support the game. Not having these will limit the experience of the game and diminish its value to the individual. 

**2.6 Apportioning of Requirements**

In case of delay, this project will be scraped and dissolved.
