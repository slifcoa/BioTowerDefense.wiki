# Sprint 2 Report
### Prepared by Sean Aubrey, Adam Slifco, Gary Fleming

## Intended Progress
The overall goal of Sprint 2 was to polish and flesh out the base game that was created in Sprint 1.

#### Level Extensibility
Whether one level leads into the next, or each can be played disjointly, the user should be able to move between levels without overlapping interference. 

#### Generalizing Prefabs
This moves the iteration needed to make changes in the Unity interface to iteration within the code, ultimately saving our time and sanity. In practice this means using a generic Enemy and Tower prefab. This is especially important with the addition of two new tower types, summing the number of unique towers to 21.

#### Tower Types
An added dimension of gameplay of choosing between three tower types. Each antibiotic has three modes of firing projectiles: The standard, rapid pea-shooter, slower area of effect projectiles, and a slower but more powerful enemy penetrating laser.

#### Enhancing Visuals
Enemies and towers more accurately reflect their real-life representations with respect to our art style while the main menu, in-game menu, and encyclopedia area receive improvements.

#### Modifying Game Mechanics
We planned to meet with our project sponsor within the first few days of this sprint. We anticipated that we would walk out of the meeting with some new ideas. This meeting changed our understanding of how the mutation mechanic should work and gave us ideas for new mechanics to simulate other aspects of the reality of antibiotic use. 

## Progress Reflection  
Overall, we accomplished all major issues and improved the look and feel of our game significantly. Generalized tower prefabs of multiple firing types can be placed in a new level to eliminate generalized enemy prefabs. However, focusing on getting these essential issues implemented correctly pushed out our plans of having the game more balanced. After meeting with our project sponsor, we decided that we needed to rework the mutation mechanic in order to more accurately reflect his vision and provide a more responsive gameplay experience. We also decided to change the look of the game so that the gameplay has an isometric view. We believe that this is a very unique design and will set our game apart from other tower defense games. By adopting this view, the tower placement mechanism also had to be reworked to handle collisions correctly. 

**Involvement**  
Each team member has continued to show great effort and contributions. We have all continued to show a desire to make a great tower defense game and have done our best to maintain consistent communication. We were all able to meet with our project sponsor during both of the meetings we had with him this sprint and expect to stay in touch as the game moves further into the balancing stage.


## Problems Encountered 
We didn't encounter any major technical issues this sprint, however we still encountered some minor issues with Git, mainly with including Scene changes in our commits.

#### Unity Scene Files
With Unity, an external editor is required to write/modify scripts. With auto-save on in the editor, changes made in the scripts are automatically tracked by Git. The issue is that with Unity-specific files, files need to be manually saved in order for the changes to be tracked by Git. This has led to multiple occurrences where one of us forgets to save our changes in the Scenes before pushing, which results in errors for the other two when they pull those changes.

## Projected Progress  
Since we had to rework more of the features than we originally anticipated, we decided to push back most of the gameplay balancing to the next sprint.  

#### Improve & Finalize Visuals
When it comes to making mobile games entertaining, impressive graphical designs is one of the main principles that must be demonstrated. We already began to improve some of the designs of our game and will look to begin iterating and reviewing designs more frequently this sprint, so that we can finalize the game graphics towards the end of the sprint. 

#### Gameplay balancing
In order for the game to be great, users must want to play the game repeatedly. The game must be designed so that it is challenging for users, but not so challenging to where they never want to play it again. Every attribute of the game must be fairly evaluated so that users must have to use a solid strategy to advance to the higher levels of the game. 

#### Application Deployment
In order to help speed up and improve the efficiency of the balancing process, we plan to get a build of our game onto the Google Play Store and the iOS app store. Both stores allow for beta testing, so we will be able to let our friends and family members test out our game before actually publishing it globally. 

## Burndown Chart  
![Screen Shot 2018-11-04 at 8.07.09 PM.png](https://images.zenhubusercontent.com/5b8450715f092e1fc804d70f/ea4983df-11c3-4731-be41-7854ee6e8699)
_Figure 1.  Sprint 2 burndown chart_  


While this chart doesn't replicate the slope of an ideal burn-down chart, we made improvements from the previous sprint. This is in large part because we have a clearer idea of when to close an issue. We now understand that it is inevitable that some closed issues may have to be reopened again. As shown by the chart, we tend to do most of our work over the weekends.  

#### Issues moved/continued to Sprint 3 
* Balance projectile speed with enemy movement speed
* Balance the quantity of enemies per wave
* Balance tower cost in relation to profit per enemy
* Balance mutation mechanic

#### Issues created
* Upgrading tower capability
* Add additional levels
* Add more content to Encyclopedia
* Enhancing visuals for towers
* Redesign level paths
* Towers have ammo
* More intelligent tower targeting

## Conclusion  
We made substantial progress this sprint. While we weren't able to achieve everything that we originally had planned, a few features required more work than we originally expected. We managed to complete the sprint without encountering any major technical issues and have gained a better understanding of how to use Git. This had made it much easier to focus on actual development of the game and avoid any setbacks. 