## Overview

Our team is tasked with building a Tower Defense styled game that applies the theme of Microbiology. The game will be designed to be deployed as a mobile application for Android and possibly for IOS. The invading enemies will be specific forms of bacteria, while the defending towers will be the antibiotics/medicine used to attack them. These towers will be preventing the invaders from infecting our vital organs, like the heart, liver, and brain. The game will uphold an educational value, as we will reflect the real world medical solutions used to treat these bacterial and viral infections. 

# Technical Considerations
## Languages / Frameworks - Discussion of languages / frameworks / APIs used (5)

The game will be built using the Unity game development engine. All scripts will be written in C# using the Visual Studio IDE, which is Unity's default text editor. 

## Code Repository Organization

## System Organization - Software architecture / organization (10), Rationale for selected approach (5)

Talk about software architecture - Mention MVC: How Unity acts as the game engine and means of communication between model and view. 
Rationale - initial learning curve that enables a higher quality product in less time: Less backend requirements such as the game engine and renderer. Fast and easy to add features and test them.

End result: Phone appliaction available on Google Play store that runs/stores game state data locally.


## Development - Evidence that required software has been installed, prototypes built, etc. (15), deployment considerations (5)

All development will take place locally on each team member's personal computers, exclusively using Unity and its integration with Visual Studio.  
![editor](https://user-images.githubusercontent.com/22190742/45591370-d516d180-b91e-11e8-9b6d-e77b13bf9a42.PNG)  
_Figure 1.  A Functional tech demo in the Unity editor. GitHub integration is shown on the right panel._

GNU Image Manipulation Program (GIMP) will be used to draw game sprites and backgrounds.   
![GIMP Example](https://user-images.githubusercontent.com/22190742/45591068-6a14cd00-b915-11e8-969b-a847392f349b.PNG)  
_Figure 2.  A rough sketch in GIMP._


Audio resources may be used such as [freesound.org](https://freesound.org/browse/tags/sound-effects/), while some sounds and especially music may be generated in Fruity Loops Digital Audio Workstation.

Deployment - Unity provides project export through Gradle based build automation.

## Non-Trivial Requirements - User experience / interface considerations (5)
**Simulates Real Science**  
Invaders and their treatments are those that exist in real life, and mirror their actual relationships as far as which treatments work upon which bacteria and to what extent. Implementation should be relatively straightforward, hard coding each actor's attributes and checking them when calculating damage done to a bacterium. The information used to determine these relationships has been generously laid bare by Dr. Morgan of the GVSU Biology Department.

**Antibiotic Reistance**  
Bacterial invaders have a random chance of developing resistance to certain weapons.
This requirement will likely be honed over multiple iterations and significant play testing. In essense, this mechanic is meant to simulate the dynamic reality of bacterial resistance in the clinical setting while making gameplay more dynamic through an element of randomness. Once a bacterium becomes resistant to an antiobiotic drug, the drug will then be useless against that type of bacterium. Resistance probability increases for an antiobiotic the more that antibiotic is used, to a greater extent for weaker antibiotics. This will prompt the player to be conscientious of how reliant they are upon a single treatment to decrease the frequency of bacterial resistance. 

While the mechanic of this feature should include a relatively simple procedure of checking enemy spawns against global resistance probability variables, it may prove the most challenging to balance. Factors to consider include keeping it grounded in reality while providing an interesting and challenging game play experience, while not overwhelming or confusing the player on top of existing mechanics. To help achieve this, as a general rule, the less frequently mutations occur, the more difficult they should be to combat.

**Art**  
The game has art that translates the microbiological setting.
While not an imperative requirement, visual art will be fundamental in creating a cohseive and polished game. Ideally, we choose an art style that is within our artistic capabilities, does not require an inordinate amount of time, and clearly translates the game setting. This likely means a somewhat cartoonish depiction to which lo-fi, 8 bit sound effects/music will complement.

### Wireframes

## Test Plan - Test Plan (10)

Play testing is most immediate and frequent feedback for both verification and validation
Less frequently, Android Studio to simulate phone environment  
Full export to a mobile device.  
Unit testing where applicable  
Mention limitations of automated testing given the hidden functionality and dependency upon Unity.

# Team Considerations
## Division of Labor - Division of labor / work environment identified (10)
Who is doing what and why: Capability? Interest?  
**Sean**  
**Adam**  
**Gary**  

## Work Policies

# Deliverables of Milestones
### Sprint 1

### Sprint 2

### Sprint 3