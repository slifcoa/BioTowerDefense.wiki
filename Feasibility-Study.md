## Overview  
Our team is tasked with building a Tower Defense styled game that applies the theme of Microbiology. The game will be designed to be deployed as a mobile application for Android and possibly for IOS. The invading enemies will be specific forms of actual bacteria, while the defending towers purchased and placed by the player will be the antibiotics used to attack them. Towers will thus prevent the invaders from infecting the player's vital organs like the heart, liver, and brain.  
 
The game will be built upon a scientific foundation by reflecting real-world medical solutions used to treat these bacterial infections. Ideally, the user will play for the fun of the game while tacitly acquiring some knowledge about the nature of microbiological defense.

# Technical Considerations  
## Languages / Frameworks  
The game will be built using the Unity game development engine. All scripts will be written in C# using the Visual Studio IDE or Notepad++, whichever editor the developer prefers to use. The game will be developed using the 2D template on Unity. We will also potentially use the GameCenter and Google Play Game Services API's to implement online rankings.

## Code Repository Organization  
The following image shows the repository's directory structure. Additional subfolders will be added as needed. Unity specific directories such as Packages and Project Settings are not included here.  

![Repo Tree](https://user-images.githubusercontent.com/22190742/45592608-3c914900-b940-11e8-9673-fa2a81592c9e.png)  
_Figure 1.  Repository tree_  

Prefabs and Scenes are Unity-specific. Prefabs are essentially classes for game components - useful if more than one is needed. Scenes define different game windows, including start, pause, and game-over screens, as well as a screen for each game level.

## System Organization  
While development in Unity presents an initial learning curve, it will ultimately allow us to spend more time crafting features and polishing the game. With respect to the Model-View-Controller design pattern, Unity provides the game engine upon which the model is run, and communicates the model to the view. Our scripts will primarily serve as the game model and will be organized with respect to game objects where possible. A single script will handle the detection and communication of player input to other objects.  

With less back-end functionality to implement, we are then able to focus development on features that affect gameplay. Unity also streamlines user interface and level building, allowing the manual addition of buttons and graphics within a Scene preview window in the editor. This way, our code only has to deal with handling the action of a button, and not loading and rendering it.

We will not need any external APIs for development outside of Unity's builtins, though external software will be used for asset creation. The 
Ultimately, once the game has been installed on a user's phone, all game data will be stored locally within a JSON file and will not need to access a database. 

## Development  
All development will take place locally on each team member's personal computers, exclusively using Unity in conjunction with Visual Studio or Notepad++. Several external programs will be used for asset creation, as follows.

![editor](https://user-images.githubusercontent.com/22190742/45605625-42546080-ba0c-11e8-8a21-7f7587a77bd8.PNG)  

_Figure 2.  A semi-functional demo in the Unity editor._   
  
GNU Image Manipulation Program (GIMP) will be used to draw game sprites and backgrounds.  

![GIMP Example](https://user-images.githubusercontent.com/22190742/45591068-6a14cd00-b915-11e8-969b-a847392f349b.PNG)  

_Figure 3.  A rough sketch in GIMP._  
  
Audio resources may be used such as [Chiptone](http://sfbgames.com/chiptone/?s=eNpjYGJ_wreMkdk14ZY2AxDUN4BIRneW3wzO9f_t_zOl7YUIyltCaJ8zEDpyBiofRqulQQ1hX2dsxDARyLD_DxGB0UQIMKDyYWbC7Kz_D4Ly_4F8ANbrMik.), [freesound.org](https://freesound.org/browse/tags/sound-effects/), while some sounds and especially music may be generated in Fruity Loops Digital Audio Workstation.

Click [**here**](https://www.youtube.com/watch?v=C5nqxzj2FPo&feature=youtu.be) for a demo of the product of these applications. (YouTube)  

**Deployment**  
Unity provides project export through Gradle based build automation. For Android, the resultant APK (Android PacKage) will be published in the Google Play store. While the initial platform target will be Android phones, if time permits, IOS and  desktop will be included.  

![Android Deployment](https://user-images.githubusercontent.com/23244484/45604919-1e425080-ba07-11e8-9d55-fe2b55cc8a63.png)

_Figure 4. Deployment on a Google Pixel 2 (Android) emulator._  
  
  
## Non-Trivial Requirements  
**Simulates Real Science**  
Invaders and their treatments are those that exist in real life, mirroring their actual relationships as far as which treatments work upon which bacteria and to what extent. Implementation should be relatively straightforward, hard-coding each actor's attributes and checking them when calculating damage done to a bacterium. The information used to determine these relationships has been generously laid bare by Dr. Morgan of the GVSU Biology Department.

**Antibiotic Resistance**  
Bacterial invaders have a random chance of developing resistance to certain weapons.
This requirement will likely be honed over multiple iterations and significant playtesting. In essence, this mechanic is meant to simulate the dynamic reality of bacterial resistance in the clinical setting while making gameplay more dynamic through an element of randomness. Once a bacterium becomes resistant to an antibiotic drug, the drug will then be useless against that type of bacterium. Resistance probability increases for an antibiotic the more that antibiotic is used, to a greater extent for weaker antibiotics. This will prompt the player to be conscientious of how reliant they are upon a single treatment to decrease the frequency of bacterial resistance. 

While the mechanic of this feature should include a relatively simple procedure of checking enemy spawns against global resistance probability variables, it may prove the most challenging to balance. Factors to consider include keeping it grounded in reality while providing an interesting and challenging gameplay experience, while not overwhelming or confusing the player on top of existing mechanics. To help achieve this, as a general rule, the less frequently mutations occur, the more difficult they should be to combat.

**Art**  
The game has art that translates the microbiological setting.
While not an imperative requirement, visual art will be fundamental in creating a cohesive and polished game. Ideally, we choose an art style that is within our artistic capabilities, does not require an inordinate amount of time, and clearly translates the game setting. This likely means a somewhat cartoonish depiction to which lo-fi, 8-bit sound effects/music will complement.

## Test Plan  

The primary means of testing will be to run and play the game within the editor window. This provides feedback if the game does not run or if there is unexpected behavior, and is the only way to determine the state of balancing factors that affect the player's experience. More exhaustive playtesting will also be used, in which player inputs are used in unintended ways with the intention of breaking the game and exposing all bugs. Unity also includes a single frame advancer that allows greater scrutiny for debugging, as well as system resource metrics to monitor efficiency and see the effect of each new feature as it is added.

Less frequently, the game will be exported to Android Studio to simulate gameplay within a phone environment. It will also repeatedly go through the full deployment process to a mobile device to assure integration and avoid any surprises once further into development.

Unit tests will be used where applicable, though the dependency of the code on the Unity engine makes this impractical or impossible in many cases.

# Team Considerations
## Division of Labor  

Since each team member's skills and interests overlap, the most practical way to initially divide the labor will be by feature, with little adherence to any overarching feature types. Once the game's core mechanics are established, we may be able to dedicate one person to graphic design, another to audio design, and the last to balancing the gameplay or refining features, though all will have a say in guiding the development of each.

**Sean**  
I am versed in designing and implementing gameplay mechanics in code, and will generally take up features such as the mutation mechanic or designing the code to calculate the damage done to a bacteria with respect to its relationship with the antibiotic.  

**Adam**  
I have basic knowledge of C# programming and game development. This is my first project using the Unity engine so the learning curve is steep, but already I have gained a moderate grasp of how to use it effectively. I'm interested in all areas of the development, especially with implementing game logic and designing the graphics of the game.

**Gary**  
I've spent a good amount of time playing a variety of games and developing a suite of game 'tech-demos' throughout my life, and I think the game design is something I want to tackle. I have a base understanding of Unity and C# at the moment, and once I can get into the swing of things I will be focusing mainly on the interactions between game objects (How towers fire, different varieties of items/attacks/etc.) and the smaller details that make a game 'feel' good.

## Work Policies

Each sprint will have its own sub-branch that acts as the master for that sprint. Each new feature will be branched from the sprint branch for development and testing. Once we believe that feature is ready to be integrated, we will merge it with the relevant sprint branch and perform any bug fixing that is necessary. At the end of each sprint, when all bugs have been fixed, we will merge the sprint branch to the master branch. The master will thus serve as a functional version for demos and should we need to fall back for an unforeseen reason.

# Deliverables of Milestones
### Sprint 1
* Finish a solid foundation for basic TD game, which will include: towers, enemies, paths, currency, health, and win/loss conditions.
* Implement bacteria/antibiotic effectiveness relationships.
* Implement a basic version of the mutation mechanic.
* Have a solid user interface system, including a functional main menu and a user-interface menu in-game.
* Add basic sound effects for critical events.
* Add basic art assets to demonstrate the intended 8-bit theme.
### Sprint 2
**Likely to change after sprint 1**
* Flesh out the details that make the TD game unique - Mutation mode up and running and "tweakable" through debug-menu, allowing for users to play and adjust the values as they test to find the 'sweet' spot.
* Fully functional Main Menu and Options Menu.
* Gameplay balancing.
* Add remaining levels (brain and liver).
* Add sound effects.
### Sprint 3
**Likely to change after sprint 2**
* Snuff out any rough-edges and make the product professional (debugging, replacing of 'placeholder' elements, etc.).
* Ensure game works on every intended platform (Android, then iOS and Windows).
* Gameplay balancing.
* Finalize art and audio assets.