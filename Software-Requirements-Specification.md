# Table of contents
* [1. Introduction](#toc_1)
  * [1.1. Purpose](#toc_1_1)
  * [1.2. Scope](#toc_1_2)
  * [1.3. Overview](#toc_1_3)
* [2. Description](#toc_2)
  * [2.1. Product Components](#toc_2_1)
  * [2.2. Users](#toc_2_2)
  * [2.3. Technology Stack](#toc_2_3)
* [3. Requirements](#toc_3)
  * [3.1. UI Requirements](#toc_3_1)
  * [3.2. Functional Requirements](#toc_3_2)
  * [3.3. Non-Functional Requirements](#toc_3_3)
* [4. Prioritization](#toc_4)
  * [4.1. Timeline by Role](#toc_4_1)
* [5. Diagrams](#toc_5)
  * [5.1. Use Case](#toc_5_1)
  * [5.2. Class Diagram](#toc_5_2)
  * [5.3. Sequence Diagram](#toc_5_3)
  * [5.4. Wireframe](#toc_5_4)

<a name="toc_1"></a>
# 1. Introduction

<a name="toc_1_1"></a>
## 1.1. Purpose
This wiki’s purpose is to define the requirements for the postApocalypticRTS desktop game. It will give a complete description of the game, nonnegotiable requirements, and how the game will be implemented. The wiki is intended to give the client an impression of what to expect in the final product and to serve as a helpful guide in the development process.

<a name="toc_1_2"></a>
## 1.2. Scope
postApocalypticRTS is a 2D real time strategy (RTS) game designed to be run in a desktop environment. The minimal objective of the game is to simply outlive all other players in an unmanaged, free roam world. The game would ultimately return control back to its player base by allowing player’s to define how they want to play the game and what the end game is to them. The initial version of the game would be made freely available to everyone in order to help establish a loyal audience. Subsequent versions with bug fixes and added features would require players to purchase the game for a one-time fee.

Gameplay revolves around the building and managing of player bases filled with interactive structures and character units. These bases will be expanded upon through resource collecting, unit training, and structural upgrades. Player versus player combat will take place through the use of soldier units that attack and defend. The environment will also pose hazards by randomly spawning zombie-like enemy units and through season-like changes.

Users will interact with the world by pointing and clicking on world elements and through a dynamic menu-system that is specifically tailored to specific elements. The free roam world will be hosted on a local server. Player’s will join this world by connecting to the server as clients via an IP address and socket number.

<a name="toc_1_3"></a>
## 1.3. Overview
The remaining sections of this wiki include the game description, game requirements, development prioritization, and various development diagrams. The game description section will discuss the various components that would need implementing into the final product and that product’s user base. 

The requirements section will detail exactly what needs to be implemented before the product can be deemed ready for release. Specific UI, functional, and non-functional requirements will be discussed.

The prioritization section will discuss which of the project’s requirements take precedence and why. It will also give a brief overview of the project’s intended development timeline.

The development diagrams section will depict any diagrams used for development that were not addressed in the previous sections. Such diagrams will include use case diagrams, and activity diagrams.

<a name="toc_2"></a>
# 2. Description

<a name="toc_2_1"></a>
## 2.1. Product Components
#### <a name="feat"/> 2.1.1 Main Features
* Top-Down 2D Real-Time Strategy Game
* Base Management
* Finite World
* Goal => Survive as long as possible
* Persistent (Continuous) Multiplayer 
* Bases/Buildings
* Collectible Resources for Unit and Building Construction 
* User Interface
* Menu System

#### <a name="feat"/> 2.1.2 Additional Features
* Random Events- Good and Bad
* Database
* Procedural Map Generation
* Weather
* Research Tree
* Day and Night Cycle 
* Enemy AI

<a name="toc_2_2"></a>
## 2.2. Users
There is only one type of user (Player) for this application and they may only interact with the desktop application to play the game. Users will be able to play the game and connect to their server of choice. There will be no user account creation due to the ability for users to connect directly to servers. User interaction will be handled by the local server assuming the players are connected to the same server. 
   
<a name="toc_2_3"></a>
## 2.3. Technology Stack
* #### Game Development Platform: Unity
* #### Language: C#
* #### IDE: Visual Studio
* #### Software Development Platform: GitHub
* #### Communication: Discord
* #### Game Art: Gimp


<a name="toc_3"></a>
# 3. Requirements

<a name="toc_3_1"></a>
## 3.1. UI Requirements
**ID:UIR1**<br>
Main window 
* _Description:_ Given that a user has downloaded and launched the application, a window will be displayed to the user.
* _Rational_: In order for the user to interact with the application.
* _Dependency_: NONE

**ID:UIR2**<br>
Title screen/Server login screen 
* _Description:_ Given that a user has launched the application and is on the main window, the main window will display the game title and connection options for joining/hosting a server
* _Rational_: In order for the user connect/host a server.
* _Dependency_: UIR1

**ID:UIR3**<br>
Server login screen status
* _Description:_ Given that a user has attempted to connect/host a server, a success or error login window will be displayed. 
* _Rational_: In order to alert the user to server connection attempt status.
* _Dependency_: UIR2

**ID:UIR4**<br>
Game Screen
* _Description:_ Given that a user has successfully connected/hosted a server, the game screen will be displayed.
* _Rational_: In order for the user to play the game.
* _Dependency_: UIR3

**ID:UIR5**<br>
In-game menu
* _Description:_ Given that a user is playing the game, the user will have the option of displaying the in-game menu screen during gameplay.
* _Rational_: In order for the user to interact with various in-game systems.
* _Dependency_: UIR4

**ID:UIR6**<br>
World map
* _Description:_ Given that a user has opened the in-game menu, the user will have the option of displaying the world map.
* _Rational_: In order for the user to view the world map for geographical information.
* _Dependency_: UIR5

**ID:UIR7**<br>
Unit commands 
* _Description:_ Given that a user has opened the in-game menu, the user will have the option of displaying unit command options.
* _Rational_: In order for the user to issue unit commands.
* _Dependency_: UIR5

**ID:UIR8**<br>
Building commands 
* _Description:_ Given that a user has opened the in-game menu, the user will have the option of displaying building command options.
* _Rational_: In order for the user to issue building commands.
* _Dependency_: UIR5

**ID:UIR9**<br>
Research tree 
* _Description:_ Given that a user has opened the in-game menu, the user will have the option of displaying the research tree.
* _Rational_: In order for the user to pick research for unit/building upgrades.
* _Dependency_: UIR5

**ID:UIR10**<br>
Exit game
* _Description:_ Given that a user has opened the in-game menu, the user will have the option of exiting the game.
* _Rational_: In order for the user to exit the game.
* _Dependency_: UIR5

<a name="toc_3_2"></a>
## 3.2. Functional Requirements
**ID:FR1**<br>
Download desktop application 
* _Description:_ The user should be able to download the game from a direct download link.
* _Rational_: In order for the user to download the software.
* _Dependency_: NONE

**ID:FR2**<br>
Server connect/host
* _Description:_ Given that a user has downloaded the software, the user should be able to connect/host a server. The user must enter the IP address and port number. 
* _Rational_: In order for the user to connect/host a server.
* _Dependency_: FR1

**ID:FR3**<br>
Play game
* _Description:_ Given that a user has successfully connected/hosted a server, the user should be able to play the game. 
* _Rational_: In order for the user to interact the game.
* _Dependency_: FR2

**ID:FR4**<br>
In-game menu
* _Description:_ Given that a user is playing the game, the user should be able to interact with the in-game menu to give various inputs to control game mechanics. 
* _Rational_: In order for the user provide inputs for the game.
* _Dependency_: FR3

**ID:FR5**<br>
Keyboard controls
* _Description:_ A user should be able to press a keyboard button and have a corresponding action happen ie. M -> Open world map. 
* _Rational_: In order for the user to quickly navigate menus and provide input for actions. 
* _Dependency_: FR3, FR4

**ID:FR6**<br>
Camera controls
* _Description:_ A user should be able to press the W, A, S, and D keys to move the game camera up, left, down, and right respectively. 
* _Rational_: In order for the user control the camera.
* _Dependency_: FR3, FR5

**ID:FR7**<br>
Mouse selection controls
* _Description:_  A user should be able to use the mouse cursor to select units/buildings in order to give them commands.
* _Rational_: In order for the user to select units/buildings.
* _Dependency_: FR3

**ID:FR8**<br>
Unit commands
* _Description:_ A user should be able to command selected units to either move, attack, or gather resources if able. 
* _Rational_: In order for the user to give units commands.
* _Dependency_: FR3, FR4, FR5, FR7

**ID:FR9**<br>
Building commands
* _Description:_ A user should be able to command selected building to either create unit, upgrade building, or create building. 
* _Rational_: In order for the user to give a building commands. 
* _Dependency_:  FR3, FR4, FR5, FR7 

**ID:FR10**<br>
Environment Map 
* _Description:_ The game map that will contain the players units/buildings and resource nodes. The game map will be manually created and have various player spawn points and resource nodes located throughout it.   
* _Rational_: In order for the user to have a visual representation of the map and elements located on it. 
* _Dependency_: FR3 

**ID:FR11**<br>
Resources
* _Description:_ Resource nodes will be located on the environment map. They will be able to be collected by a players units. A player may also take another players resources if they destroy their base by attacking it with units. Resources will be used to create additional units/buildings and upgrade said units/buildings.  
* _Rational_: In order for the user create units/buildings and upgrade them.  
* _Dependency_: FR10

**ID:FR12**<br>
Multiplayer
* _Description:_ The environment map will contain multiple players that are playing on the same server. The players may attack one anothers units/bases for resources.
* _Rational_: In order for the users to play together.  
* _Dependency_: FR2, FR3  

<a name="toc_3_3"></a>
## 3.3. Non-Functional Requirements
**ID:NFR1**<br>
Frame Rate 
* _Description:_ Average Frame rate should remain above 10 or preferably 20 frames per second.
* _Rational_: In order to ensure optimal gameplay. 

**ID:NFR2**<br>
Maintainability
* _Description:_ Code should be written in a readable manner and oragnized in folders to allow files to be edited with ease. Variables should easily be editable through unity to allow quick updating and editing. Prefabs should be utilized to ensure easy implementation of game objects.  
* _Rational_: In order to allow easy editing of code and unity systems.

**ID:NFR3**<br>
Operating System
* _Description:_ The game .exe file should properly run on computers that use the Windows 10 operating system. 
* _Rational_: In order to ensure the game is playable.

**ID:NFR4**<br>
Graphics/Animations
* _Description:_ Game should make use of animations that are enjoyable to watch and enhance immersion. Graphics should also be enjoyable to look at and not overly bright or irritating to the player. Game sprites should be representative of the game objects they are attached to and how they function in the game.  
* _Rational_: In order to add variety to the visuals.

**ID:NFR5**<br>
Sound Effects
* _Description:_ Game should have sound effects to further increase immersion.
* _Rational_: In order to increase player immersion.

**ID:NFR6**<br>
Soundtrack
* _Description:_ The game should have a background soundtrack to  
* _Rational_: In order for the user see position and explored areas.  

<a name="toc_4"></a>
# 4. Prioritization

<a name="toc_4_1"></a>
## 4.1. Milestone 2
| Goal  | Description | Lead Team Member |
| ------------- | ------------- | -------------|
| Environment Map | Map to play on  | Freddie Walls |
| Basic User I/O | Inputs | Everyone |
| Camera Control  | WASD  | Jace Black |
|Units & Unit Movement Control  | Point and Click   | Steven Ramos |
| Create Building | Place a base building  | Martin Garcia |
| Sprites         | Graphical elements |  Steven Ramos/Jace Black |
| Enemy AI      | Enemies to fight players |  Justin Baradin |

<a name="toc_5"></a>
# 5. Diagrams

<a name="toc_5_1"></a>
## 5.1. Use Case
![Use Case](https://media.discordapp.net/attachments/363111965326835713/521489504096223263/RTS_thing.png?width=1398&height=865)
<a name="toc_5_2"></a>
## 5.2. Class Diagram
![Class Diagram](https://cdn.discordapp.com/attachments/353774803511017474/521925006968619012/Group_Project_Class_Diagram.png)
<a name="toc_5_3"></a>
## 5.3 Sequence Diagram
![Sequence Diagram](https://media.discordapp.net/attachments/350453926102827018/522164361590997052/Sequence_Diagram_1.png)
<a name="toc_5_4"></a>
## 5.4. Wireframe
![Main Page](https://github.com/csuFresno-csci150-F18-L330-T3/postApocalypticRTS/blob/master/Documentation/Wireframe%201.0.png)


![Game Screen](https://github.com/csuFresno-csci150-F18-L330-T3/postApocalypticRTS/blob/master/Documentation/gameScreen.PNG)

![Game Screen 2](https://github.com/csuFresno-csci150-F18-L330-T3/postApocalypticRTS/blob/master/Documentation/Game%20WireFrame.png)



