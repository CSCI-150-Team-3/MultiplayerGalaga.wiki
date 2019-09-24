**Directories**
* [Brief Summary of Specifications](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/Brief-Summary-of-Specifications)
* [1. Introduction](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/Introduction)
* [2. Overall Description](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/Overall-Description)
* [3. Specific Requirements](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/Specific-Requirements)
* [4. Prioritization and Release Plan](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/Prioritization-and-Release-Plan)
* [Meeting Information](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/Meeting-Information)
* [Software Requirements Specifications (SRS)](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/Software-Requirements-Specification-(SRS))
<hr />

### Google Docs link to SRS:
https://docs.google.com/document/d/1lSTpT7VmdV-zXloEckBWD5kvbulzBdhlYKRRLe-lv4k/edit?usp=sharing

# **1. Introduction**

**1.1 Purpose**

* This document will present a detailed description of the requirements for the Multiplayer Galaga game. This document is intended to be used as a guideline during the development of the game. It will clearly describe the required features and constraints for the first version.

**1.2 Scope**

* The Multiplayer Galaga game will be a desktop based entertainment product designed for single or multiplayer play. The application will be provided for free and will require an active network connection for multiplayer play. Players past play statistics will be retained in a database for future play and use in matchmaking for multiplayer.

**1.3 Definitions, acronyms and abbreviations**

# **2. Overall Description**

**2.1 Product Perspective**

* This project consists of two separate entities. The first is the desktop application that will be the entirety of the game. This will be playable by a local host player on a computer and will store local data such as a players character, in game user data such as unlockable ships or player progress, and preset highscores or player highscores. The second will need to be an internet portal for connecting with other players, challenging them, and saving local character data to the database for those with internet connectivity. 

* The desktop app will need to have the option to connect to the internet for multiplayer capability. The internet host will need to be able to handle multiple players playing games in parallel or with each other with minimal failures, crashes, etc. This web portal will allow players who have internet connection to sync their characters to it and allow them to see their progress in game, unlockables, and will allow players to view their statuses of game play, this will include wins, player “kills”, and even leaderboard placements.

* The web portal will need a database for players to store their characters. This database will store all player data and can be synced when players return to the portal and have made more progress in their games. This will be a great use for competitive online players who seek to play multiplayer more than play the offline storyline. Unfortunately the players that do not have internet will have to keep all data stored on their local device until they acquire internet connectivity. This database should only be used for tracking player progress and status not the core game or its data, that will be used by the host only.

**2.2 Product Functions**

* With the desktop application, a player will be immersed in a world of classic 8bit style sprites which will simulate science fiction fueled space battles! The desktop game will be a fun and challenging adventure with multiple levels of ever increasing difficulty in the campaign/ story mode. This game can be played without an internet connection and allows players to try for high scores and discover hidden secrets.

* The desktop app, when connected to the internet, will allow the player to take a space battle to other players through matchmaking. Those that have the desktop app installed can select the multiplayer option and battle other players online. The two players can connect together over an internet connection and battle for galactic supremacy! Their wins, damage, “kills”, amongst other stats, will be saved in the database for the player and their opponents to view to size up potential opponents or friends. 

* The web portal will be just another way for players to connect and either make friends or rivalries. The web will allow the player to boast and brag about their earned wins while making it easy to set up private multiplayer matches to help see who is the best in the galaxy!

**2.3 User Characteristics**

* There are only two types of users that will be interacting with the system: the players and the administrators. The players will be the ones who operate the desktop application and will be using the online web portal. The players will be able to play the game, in either campaign mode or multiplayer mode on the desktop application. The player will also be able to access the web portal where they can access their own and other players statuses and other game related material.

* Administrators will be in charge of online activities. They will assist in errors players have with stored online data and serve as online security making sure that players who are not adhering to the online code of ethics are punished, by either suspending their accounts, or banning them if worse comes to worse. 

**2.4 Constraints**

* The internet will be a constraint for features of the desktop application. Internet will be necessary for the web portal and the multiplayer function of the desktop app. The web portal will be constrained by the database storage. The database will have a limited amount of storage space so this will be an obvious constraint.

**2.5 Assumptions and Dependencies**

* Since the program is run as a desktop app, we will assume that the host computer will have enough hard drive space to store the game, will have a graphics chip powerful enough to process the images, and a fast enough processor to support the game. Not having these will limit the experience of the game and diminish its value to the individual. 

**2.6 Apportioning of Requirements**

* In case of delay, this project will be scraped and dissolved.

# **3. Specific requirements**

**3.1 User Interfaces**

* A user of the application should initially be presented with a title screen providing several options for the user to select(campaign, multiplayer, settings). Each selection will redirect the user to a different screen. The background of the title page should show a short clip of the multiplayer gameplay on repeat. Creating an online login is completely optional and is only required for syncing data to the server database and for multiplayer gameplay. The Campaign can be completed without providing login credentials.

* The Campaign will provide a short tutorial and storyline for the game. It is recommended to play the campaign to learn all the game mechanics and become accustomed to the pace of the game. The Campaign will ramp up in difficulty until reaching the final stage.

* The Multiplayer will match the user with another user through a custom matchmaking algorithm created by the development team. If the algorithm fails to connect the user to similarly skilled opponent then it will expand its search to find the first available user that is ready to play. The multiplayer will display your ship and play area on the bottom half of the screen facing upwards, and the opponents play area and ship on the top facing downwards. The first to win 2 out of 3 rounds wins the match.

* The settings menu will allow the user to change the volume of different audio components in the game. Customize the keybindings on their keyboards/gamepads. And also allow other small changes to the user experience such as brightness and resolution.

**3.1.2 Hardware interfaces**

* The application will support hardware interfaces natively supported by the Unity development engine. This includes mouse, keyboard and gamepads.

**3.1.3 Software interfaces**

**3.1.4 Communication interfaces**

* A network connection (wired or wireless) will be required for multiplayer matchmaking. A simple chat interface will be provided for matched players to communicate during and after the game. This will serve as a way to make new friends for private matches.

**3.2 Functional Requirements**

* This section includes the requirements that specify all the fundamental actions of the software system.

**3.2.1 User Class 1 - The User**

**3.2.1.1 Functional requirement 1.1**

**3.3 Performance requirements**

**3.4 Design constraints**

**3.5 Software system attributes**

Prioritization and Release Plan

**4.1 Choice of prioritization method**

**4.2 Release Plan**

Prioritization and Release Plan


