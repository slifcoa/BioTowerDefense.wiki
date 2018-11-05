# Sprint 2 Report
### Prepared by Sean Aubrey, Adam Slifco, Gary Fleming

## Intended Progress
The overall goal of Sprint 2 was to polish and flesh out the base game that was created in Sprint 1.

#### Level Extensibility
While consistent reliance upon the encapsulation of code to ease integration and extensibility has proven itself useful, we have mostly designed our scripts as though only existing within a single level of the game. Sprint 2 will include adding more levels, which may require significant redesign in certain areas of the code to account for what must be reset between levels. While this is not anticipated to be a major impasse, it is difficult to determine the complexity of the issue until we have begun to solve it. This should be a high priority concern in Sprint 2.

#### Generalizing Prefabs
Mostly as a way to reduce the amount of items to update and keep track of in Unity's interface, we intend to delineate between enemy and tower types within the code rather than by having multiple "prefabs" for each tower and instance type. Prefabs are essentially GameObject classes that encapsulate the object's functions, graphics, and audio. This will not effect the game's functionality but will be significant to ease development.

#### Tower Types
An added dimension of gameplay will be choosing between three tower types. Each antibiotic will have three modes of firing projectiles: The standard, rapid pea-shooter, slower area of effect projectiles, and a slower but more powerful enemy penetrating laser. Development of this addition will benefit from having generalized prefabs as previously mentioned.

#### Enhancing Visuals
Since design is more of an iterative process. We plan to improve the visuals of our enemies and towers so that they more accurately reflect their real life representations. We also plan to enhance the design of many other areas of our game, like the main menu, in-game menu, and encyclopedia area. This iteration will serve as a stepping stone to finalizing our designs after this sprint.

#### Modifying Game Mechanics
We planned to meet with our project sponsor within the first few days of this sprint. We anticipated that we would walk out of the meeting with some new ideas. This meeting changed our understanding of how some of the mechanics should work. This resulted in having to tweak some of the game's core components before moving forward. 

## Progress Reflection  
Overall, we got a good amount of our issues done and improved the look and feel of our game significantly. Although, we weren't able to tackle all of the issues that we had originally planned on finishing. Primarily with balancing the gameplay. In order for us to test out and balance the gameplay, we needed to improve some of the gameplay mechanics first. After meeting with our project sponsor, we decided that we needed to rework the mutation mechanic in order to more accurately reflect what he wanted. We also decided to change the look of the game so that the gameplay has an isometric view. We believe that this is a very unique design and will set our game apart from other tower defense games. By adopting this view, the tower placement mechanism also had to be reworked to handle collisions correctly. 

**Involvement**  
Each team member has continued to show great effort and contributions. We have all continued to show a desire to make a great tower defense game and have done our best to keep the team communication flowing. We were all able to meet with our project sponsor during both of the meetings we had with him this sprint. Hopefully, we can all continue to maintain this amount of effort going into the next sprint. 


## Problems Encountered 
 
We didn't encounter any major technical issues this sprint, however we still encountered some minor issues with Git, mainly with including Game.Unity changes in our commits.

#### Game.Unity file
With Unity, an external editor is required to write/modify scripts. With auto-save on in the editor, changes made in the scripts are automatically tracked by Github. The issue is that the Game.Unity file is only modified inside of Unity and doesn't auto-save, so it needs to be manually saved in order for the changes to be tracked by Git. This has led to multiple occurrences where one of us forgets to save our Game.Unity changes before pushing, which results in errors for the other two when they pull those changes.

## Projected Progress  

Since we had to rework more of the features than we originally anticipated, we decided to push back most of the gameplay balancing to the next sprint.  

#### Improve & Finalize Visuals.
When it comes to making mobile games entertaining, impressive graphical designs is one of the main principles that must be demonstrated. We already began to improve some of the designs of our game and will look to begin iterating and reviewing designs more frequently this sprint, so that we can finalize the game graphics towards the end of the sprint. 

#### Gameplay balancing.
In order for the game to be great, users must want to play the game repeatedly. The game must be designed so that it is challenging for users, but not so challenging to where they never want to play it again. Every attribute of the game must be fairly evaluated so that users must have to use a solid strategy to advance to the higher levels of the game. 

#### Application Deployment.
In order to help speed up and improve the efficiency of the balancing process. We plan to Get a build of our game onto the Google Play Store and the iOS app store. Both stores have allow for beta testing, so we will be able to let our friends and family members test out our game before actually publishing it globally. 

## Burndown Chart  
![Screen Shot 2018-11-04 at 8.07.09 PM.png](https://images.zenhubusercontent.com/5b8450715f092e1fc804d70f/ea4983df-11c3-4731-be41-7854ee6e8699)
_Figure 1.  Sprint 2 burndown chart_  


While this chart doesn't replicate the slope of an ideal burn-down chart. We made improvements from the previous sprint. This is in large part because we have a more clearer idea of when to close an issue. We now understand that it is inevitable that some closed issues may have to reopened again. As shown by the chart, we tend to do our best work over the weekends.  

#### Issues moved to Sprint 3 
* Balance projectile speed with enemy movement speed
* Balance the quantity of enemies per wave
* Balance tower cost in relation to profit per enemy
* Balance mutation mechanic

#### Issues created
* Upgrading tower capability.
* Add additional levels.
* Add more content to Encyclopedia.
* Enhancing Visuals for Towers.

## Conclusion  
We made substantial progress this sprint. While we weren't able to achieve everything that we originally had planned, a few features required more work than we originally expected. We managed to complete the sprint without encountering any major technical issues and have gained a better understanding of how to use Git. This had made it much easier to focus on actual development of the game and avoid any setbacks. 


