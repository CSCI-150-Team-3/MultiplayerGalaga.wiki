**Directories**
* [Brief Summary of Specifications](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/Brief-Summary-of-Specifications)
* [1. Introduction](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/Introduction)
* [2. Overall Description](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/Overall-Description)
* [3. Specific Requirements](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/Specific-Requirements)
* [Wire Frame](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/Wire-Frame)
* [UML Use-Case Diagram](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/UML-Use-Case-Diagram)
* [UML Class Diagram](https://github.com/CSCI-150-Team-3/MultiplayerGalaga/wiki/UML-Class-Diagram)
<hr />

# 3. Specific Requirements

**3.1 User Interfaces**

A user of the application should initially be presented with a title screen providing several options for the user to select(campaign, multiplayer, settings). Each selection will redirect the user to a different screen. The background of the title page should show a short clip of the multiplayer game play on repeat. Creating an online login is completely optional and is only required for syncing data to the server database and for multiplayer game play. The Campaign can be completed without providing login credentials.

The Campaign will provide a short tutorial and story line for the game. It is recommended to play the campaign to learn all the game mechanics and become accustomed to the pace of the game. The Campaign will ramp up in difficulty until reaching the final stage.

The Multiplayer will match the user with another user through a custom matchmaking algorithm created by the development team. If the algorithm fails to connect the user to similarly skilled opponent then it will expand its search to find the first available user that is ready to play. The multiplayer will display your ship and play area on the bottom half of the screen facing upwards, and the opponents play area and ship on the top facing downwards. The first to win 2 out of 3 rounds wins the match.

The settings menu will allow the user to change the volume of different audio components in the game. Customize the keybindings on their keyboards/game pads. And also allow other small changes to the user experience such as brightness and resolution.

See wire frame for a full visual representation.

**3.1.2 Hardware interfaces**

The application will support hardware interfaces natively supported by the Unity development engine. This includes mouse, keyboard and game pads.

**3.1.3 Software interfaces**

The user is able to play the game offline through no internet connectivity, or play with another player through multiplayer. The user is able to register for an account which when registered, adds a user to an online database. After registering the user is able to login to the game and connect a network to play with other users online. The user is also able to change game settings such as keybindings, brightness, volume, resolution, etc.

**3.1.4 Communication interfaces**

A network connection (wired or wireless) will be required for multiplayer matchmaking. A simple chat interface will be provided for matched players to communicate during and after the game. This will serve as a way to make new friends for private matches.

**3.2 Functional Requirements**

This section includes the requirements that specify all the fundamental actions of the software system.

* **FR: ID 1**
    * Title: **Main Menu**
    * Description: Displays Campaign, Multiplayer, and Settings Buttons.
    * Rationale: So players can navigate through the menus.
    * Dependencies: ID2, ID3, ID4

* **FR: ID 2**
    * Title: **Campaign** 
    * Description: Start the single player campaign.
    * Rationale: Used to start the single player game.
    * Dependencies: ID1

* **FR: ID 3**
    * Title: **Multiplayer**
    * Description: Brings User to the multiplayer menu.
    * Rationale: So players can navigate through the  multiplayer menus.
    * Dependencies: ID1

* **FR: ID 4**
    * Title: **Settings**
    * Description: Directs users to the settings menu.
    * Rationale: Users will be able to change Video and Audio settings.
    * Dependencies: ID1

* **FR: ID 5**
    * Title: **Quit**
    * Description: Closes the application.
    * Rationale: So that users can close the game application.
    * Dependencies: ID1

* **FR: ID 6**
    * Title: **Single Player Game Scene**
    * Description: Users can access the game scene and play the campaign.
    * Rationale: So that user's will be able to play the single player portion of the game.
    * Dependencies: ID1, ID2

* **FR: ID 7**
    * Title: **Login**
    * Description: Users will be able to enter their username and password.
    * Rationale: So that users can create an account.
    * Dependencies: ID1, ID3

* **FR: ID 8**
    * Title: **Register**
    * Description: User's can create an account.
    * Rationale: So that users can use their username and password credentials to login.
    * Dependencies: ID1, ID3, ID5

* **FR: ID 9**
    * Title: **Matchmaking**
    * Description: Looking for other players
    * Rationale: User is searching for other players to have a multiplayer game session.
    * Dependencies: ID1, ID3, ID7

* **FR: ID 10**
    * Title: **Multiplayer Game Scene**
    * Description: User's can access the multiplayer game scene instanced for two users.
    * Rationale: So that a user can play with another user.
    * Dependencies: ID1, ID2, ID3

**3.2.1 Non-Functional Requirements**

This section includes the non-functional requirements of the software system.

* **NFR: ID 1**
    * Title: **Usability**
    * Description: The UI is simple and user friendly.
    * Rationale: The system and the buttons are sufficient enough to convey information to the user which will indicate the user how to use and play the game.

* **NFR: ID 2**
    * Title: **Availability**
    * Description: Updates and new features will not affect the current state of the game unless a big update occurs. 
    * Rationale: The system and the buttons are sufficient enough to convey information to the user which will indicate the user how to use and play the game.

* **NFR: ID 3**
    * Title: **Efficiency**
    * Description: No FPS drops, lag or delay, instantaneous response time within the UI or game
    * Rationale: Fast response time is needed for this game.

* **NFR: ID 4**
    * Title: **Scalability**
    * Description: Game system is easy to run, doesn't require high GPU or CPU requirements 
    * Rationale: Overall system requirements are low and performance is high leaving much room for more content
    

