Grading:  
https://docs.google.com/document/d/1wWK4xchDhX6mdkTlF52siausXzkcadSE4K0YiswRnB0/edit#

Example:  
https://drive.google.com/file/d/0B6YIADNjhPsxUEtfUC16ZXE5WjA/view

# Sprint 1 Report
### Prepared by Sean Aubrey, Adam Silfco, Gary Fleming

## Intended Progress
The goal of sprint1 was to have all essential game mechanics implemented. 
 
**Enemies, Towers, Projectiles**  
These are the essential game objects that must interact with each other. Enemies must route their way to the organ, towers must be placeable, target bacteria, and fire projectiles. Projectiles must reach their intended target and damage the enemies.

**Bacteria/Antibiotic Relationships**  
This requirement simulates the interactions of antibiotics with bacteria as they exist in real life. In the game, this means that bacteria are only damaged by certain antibiotics to a certain degree. This requirement is fundamental and should be fully implemented.

**Bacteria Mutation**  
This requirement is fundamental, though its implementation was somewhat left to our creative discretion. Essentially, bacteria must have a random chance of spawning with immunity to certain antibiotics. For example, if a bacteria spawns with resistance to vancomycin, it is also resistant to amoxicillin and methicillin since they are weaker antibiotics. The chance for a bacteria to become resistant increases to a specific antibiotic the more that antibiotic is used.

**Basic Implementation of Menus**  
This is an inherent necessity of the game - to navigate menus to control game settings, save and load, etc. Our goal was to simply shape the basic design for each menu and add any essential functionality.

**Art Style**  
We intended to include enough graphical art only to suggest a specific art style that is simple enough to be done easily while also lending itself to a professional, polished look.


## Progress Reflection  
We have successfully implemented all essential game mechanics. Enemies spawn and move towards the organ while towers can be placed and shoot them. Projectiles fire and collide with enemies, though the projectile movement in relation to enemy speed is not currently optimized and needs review. The bacteria that is collided with only takes as much damage as its relationship with the projectile's antibiotic type allows. We used associative arrays with strings as keys for compact and human-readable lookup of these relationships. Enemies have a chance of mutating resistance to a specific antibiotic, the chances of which increase each time an enemy is killed. These chances are global variables that persist and are modified throughout the level. While operable, we have yet to implement a way these chances will eventually decrease.

All intended menus have been implemented with all core and some non-essential functionality. The art style for menus and the game was initially a lo-fi, 8-bit theme, though this has since been supplanted by a more modern, minimalist theme that we think will be approachable by a wider audience while achieving our requirement of being relatively easy to design yet polished looking. 

**Involvement**  
All team members have contributed significantly and continuously. ZenHub has been useful in tracking who is working on an issue, though our communication has been continuous enough that checking the ZenHub columns has become more of an afterthought. All members share enough of an interest in the success of the project to produce quality results completed in a timely manner. The success of the project being more important than our individual preferences has allowed open communication for the give and take of ideas and the discussion of their pros and cons without impasse.

## Problems Encountered  
There were no significant set backs or unforeseen barriers, though it is worth noting regular technical annoyances.

**Unity Specific Oversight**  
Despite some team members having prior experience with the Unity engine and its interface, a non-trivial amount of time was spent looking through the code to resolve bugs and unintended behavior, the source of which was instead dependent upon faculties of the interface. Enemies spawned on top of each other, for example, was a result of having two EnemyManager scripts attached to two different GameObjects in the interface resulting in two enemy spawners, an issue completely unrelated to code. In the future, better practice would be to spend less time pruning through code before raising doubts about faulty or missed connections in the interface.

Furthermore, while integrating Unity with GitHub has been mostly successful, it is proving to be a longer learning curve than anticipated. Our primary issue has been interface modifications that are not being included in pushes. This has required us to be more attentive to whether or not code that may have worked perfectly for the individual is doing so for the rest of the team, taking away some of the confidence in working asynchronously that GitHub is designed to afford. However, we have recently noticed the addition of a file type in the .gitignore, the origin of which we cannot source, which has likely been the culprit to some of these grievances.

## Projected Progress  
With all essential functionality in place, Sprint 2 will continue mostly as planned. We will focus more on tuning existing features and game variables into a balanced state that highlights and utilizes the essential mechanics of the game to enable an enjoyable user experience. However, there are some unanticipated hurdles.

**Level Extensibility**  
While consistent reliance upon the encapsulation of code to ease integration and extensibility has proven itself useful, we have mostly designed our scripts as though only existing within a single level of the game. Sprint 2 will include adding more levels, which may require significant redesign in certain areas of the code to account for what must be reset between levels. While this is not anticipated to be a major impasse, it is difficult to determine the complexity of the issue until we have begun to solve it. This should be a high priority concern in Sprint 2.

**Generalizing Prefabs**  
Mostly as a way to reduce the amount of items to update and keep track of in Unity's interface, we intend to delineate between enemy and tower types within the code rather than by having multiple "prefabs" for each tower and instance type. Prefabs are essentially GameObject classes that encapsulate the object's functions, graphics, and audio. This will not effect the game's functionality but will be significant to ease development.

**Tower Types**  
An added dimension of gameplay will be choosing between three tower types. Each antibiotic will have three modes of firing projectiles: The standard, rapid pea-shooter, slower area of effect projectiles, and a slower but more powerful enemy penetrating laser. Development of this addition will benefit from having generalized prefabs as previously mentioned.

## Burndown Chart  
![Burndown](https://user-images.githubusercontent.com/22190742/46588082-21f45080-ca64-11e8-9045-96f00b71788c.png)  
_Figure 1.  Sprint 1 burndown chart_  

Our burndown chart appears to reflect a lengthy term of procrastination followed by last-minute crunching, though this was not the case. It instead reflects the ambiguity of determining the point at which a feature can be considered closed. Many features had a foundation early on yet remained in Development or the Review/QA pipeline since they required continuous updates to conform to new developments in the rest of the program. In the future, we will close issues once the foundation or core functionality for a feature has been built, despite the necessity of revisiting it.
 
**Requirement Complexity**  
Though the burndown chart does not express it, all requirements have been achieved within the sprint duration without much necessity for last-minute crunching. As a result, no issues have been pushed back to Sprint 2. While our general notions of what we could accomplish in the time frame were fairly accurate, the numeric complexity estimations for each issue could have been better. Specifically, higher complexities could be defined by issues that are less definable, meaning tasks that do not have an obvious solution and may take more time to research. 

**Issues Created**  
* Additional level(s)  
* Add tower firing types  
* Increase text resolution  
* Generalize prefabs  
* Balance projectile speed with enemy movement speed
* Balance the quantity of enemies per wave
* Balance tower cost in relation to profit per enemy
* Balance mutation mechanic
* Polish graphics
* Improve enemy appearance and animations
* Improve tower appearance and animations

## Conclusion  
Our progress is on par with our estimations and we have the foundation of a game. This has come as the result of regular communication and a mutual desire to build a quality product, which will be essential in discussing the nuances of how the game should be balanced in the remaining sprints.
