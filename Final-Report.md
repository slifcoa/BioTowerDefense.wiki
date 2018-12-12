## Abstract
Microbio TD is a game that depicts the battle between bacteria and antibiotics using the "Tower Defense" paradigm. In typical tower defense fashion, players must place antibiotic 'towers' around a path that leads to vital organs, and stave off incoming 'enemy' bacteria. The game centers around the mutation mechanic, and players must constantly juggle what antibiotics they choose to use in order to avoid creating super bacteria and failing to defend the organs. The goal is to make a game that is both engaging and educational, in which the player learns the correct way to use antibiotics through gameplay.

## Introduction
Many people do not know or realize the significance of the consequences of using antibiotics improperly. We may assume that since an antibiotic worked once it will continue to do so, or that there’s no need to take the full prescription once our symptoms clear up. Microbio TD aims to show players that notions like these have consequences in the game as they do in life. Namely, the consequence of antibiotic resistance – mutant super-bacteria that has developed beyond our capacity to manage it.  

Users’ main concern, other than not letting enemy bacteria reach the organ, is keeping the mutation chances for those bacteria as low as possible. This means users deploying a diversity of antibiotic types, or towers, in their most effective positions and at the appropriate time without over or underusing them.  

To emulate this, we implemented a mutation algorithm that is the core component to the gameplay. All bacteria spawns without any antibiotic resistance. Each time the user places or refills a tower, each bacteria's chance to mutate when hit by a projectile grows more and more likely for that antibiotic type. This reflects the real-time consequences that antibiotic overuse can have when trying to fight off bacteria. In order to progress into deeper waves of the game, users must understand that there is a certain hierarchy to follow when purchasing towers and placing them along the path.  

Of course, there are more specific details to microbiology that would convolute and overcomplicate the gameplay if implemented, so we invented "The Lab". The Lab is an area where users can go to learn more about each individual antibiotic, bacterium, and other educational aspects such as the mutation mechanic. In order to encourage users to use this feature and add a layer of progression to the game, all individual artifacts are initially locked. The only way for users to unlock them is by clicking on a dropped logbook in the game itself. This technique aims to motivate users to learn more about each individual item and therefore boost their overall knowledge about the relationship between antibiotics and bacteria.  

As found in gameplay and extended in The Lab, we believe that the method of encasing the educational aspect within a game paradigm works in synthesis, creating a more compelling and substantive gameplay experience. Though for this synthesis to be achieved, the quality of gameplay must come first.  

 
# MicroBio Tower Defense
## Gameplay
### Mutation Mechanic  
The mutation mechanic is the center piece of the game and to our knowledge a unique feature in the tower defense genre. Though bacteria mutation happens very infrequently in real-life, this feature provided a compelling opportunity for dynamic gameplay and was consequently brought further into the forefront of the game with each iteration. 
The goal of the mutation mechanic was to directly and dynamically reflect the consequences of the player’s decisions to use an antibiotic. This meant that bacteria would have the chance to mutate each time it’s hit by a projectile. The player’s decision is then a multilayered problem:  
* Which antibiotic type to choose from
* Where to place it
* When to refill it

Where to place a tower depends partially upon what type of tower it is. Each of the first five antibiotic types is progressively more potent than the previous ones. They all afflict the same amount of damage, though if a bacterium has mutated resistance against the least potent antibiotic then that tower will be useless against that particular bacterium, though a tower of higher potency will be effective. (Unless the bacterium mutates against it, too). Thus, the ideal strategy is to sequence tower placement such that bacteria are exposed to increasingly more potent towers the further they get down the path, with the assumption that some bacteria will mutate along the way.  

Towers have ammo and are unable to shoot once empty. This mechanic displaces the user’s commitment to placing a tower over time. Since each refill will increase mutation chances, a refill is analogous to taking another dose of the antibiotic. This creates a new opportunity for player error, and thus a new opportunity for success. A player can choose to refill a tower when it’s needed, and will suffer the consequences of refilling a tower when it’s not needed.  

### Bacteria/Antibiotic Relationships  
One aspect of the gameplay that adheres closely to real-life is in the damage relationships between the four bacteria and seven antibiotics. As indicated in Figure 1, the towers are color coordinated according to their relationships. The first five are colorful and move from cool to warm colors with the potency of the antibiotic, while the last two are black and white, signifying them as equals of a separate category.  

![table](https://user-images.githubusercontent.com/22190742/49840368-159cb480-fd81-11e8-99f1-1dad9910fc5a.PNG) 
_Figure 1. Bacteria/Antibiotic damage relationships_ 

The presence of Tuberculosis, which is unaffected by the first five antibiotics, presents the requirement of Rifampicin and Isoniazid which are usually used in conjunction in medical practice. Rifampicin and Isoniazid are not otherwise useless, however, and provide an out for the player in the event that a non-TB bacterium has mutated against all available defenses. While they cannot be mutated against by the first five bacteria, if the player relies on using them in substitution of managing the first five types correctly, their mutation chances will be needlessly high once Tuberculosis comes along.  

## Graphics
### Isometric View (Microsoft Paint 3D)
Early on in the semester, we designed the game to look distinctly 2D. Towards the end of the second sprint, a couple of us had the bright idea to incorporate an isometric view to the game. This would give off the illusion that it is a 3D game. All of the sprites and images displayed are imported as 2D, but they are built in Microsoft Paint 3D as 3D objects. We feel much better about this design and it gives our game a unique look that you rarely see in tower defense games.  

![image](https://user-images.githubusercontent.com/22190742/49886978-20029100-fe09-11e8-851f-778417c2b33a.png)  
_Figure 2. Editing Lung map in Paint 3D_

## The Lab
The lab is an area in our game that is serves as an educational resource to the user. This is where users can go to learn much more about all of the included antibiotics and bacterium. Other educational aspects like the mutation mechanism are also included in this area. We understood that one of the pitfalls of this area is that most users won’t be motivated to go check it out. So we decided to incentivize it by making all of the resources in the lab locked initially. The only way to be able to view these resources is by unlocking each one in the game. This will promote users to view these items by seeing them as a reward instead of a lesson.
 
![The Lab](https://user-images.githubusercontent.com/23244484/49882310-5686de80-fdfe-11e8-94aa-6802ecca358b.png)
_Figure 3. Displaying Pneumoniae Information in The Lab_ 

## Deployment
### Beta Version on Android
Towards the end of the semester, we were able to publish our application onto the Google Play Store. Right now, it is only a beta version with several users. We plan to promote it to the production stage once most of the features in our future work section have been accomplished. Recently, we have become more familiar with releasing new versions of our application onto the play store after experiencing a few issues early on. 

![Microbio TD on Google Play Store](https://user-images.githubusercontent.com/23244484/49841655-5ea33780-fd86-11e8-9dfb-f138c50bc6a8.png)
_Figure 4. Microbio TD on the Google Play Store_ 


### Potential for iOS, Mac, & PC
One of the biggest benefits of developing in Unity is that it provides the ability to export a game to several platforms without modifying any of the code. Each Unity project has a built in asset file for Project Settings. These settings are used to store any of the platform specific build options needed for deployment. This makes it very easy for us as developers to switch between platforms. With this capability, we have the potential to deploy this game to iOS, Mac, & PC. 
## Areas Of Technical Growth
### Gary
Throughout the course of this project, I got to to work with a great team where each member was invested and enthusiastic about the product. I've learned a lot in terms of both technical and non technical skills. To be involved in a structured development cycle that resulted in a product that could be put out to the public was very fulfilling, and I'll get to walk away with a wealth of experience.

With regards to technical improvement, I've both learned to use new systems flat out and also improved my skills with others. Unity, C# and Zenhub were all things that I haven't used before. Unity was certainly a hill to climb in terms of learning curve, as it seemed to do things differently in terms of what I could call 'object structure'. After learning how to use it, and after much complaining, I found it to be advantageous a times, and kind of "got it". C# was really easy to jump into after having done much with Java and C. Zenhub was an interesting system to use, it was easy to get the hang of, if hard to decide on what to create as issues. Finally, this whole experience has made me better with Git and Github, as there were many issues that arose during the project, and solving them allowed me to gain necessary experience to avoid them in the future.

With regards to non technical improvement, interacting with the group and our sponsor was really valuable in terms of allowing me to work on communication, see what works and what doesn't, and try to be a more effective communicator. This was also done through the in-class presentations, and even PCEC Project day, where I was able to work on my worst fear: public speaking. I really feel like I improved in these areas and I had a blast doing it.

Overall, I've gained a lot of valuable experience and I really do feel like this project allowed me to grow and improve in several key areas.

### Sean  
I had prior experience with Unity, though as with anything, if you don’t use it, you lose it. Unity’s interface provides a learning curve no matter your background, though it is made much easier once you understand its component-based implementation. I had also made multiple semester length sized games before both for school and independently.  

However, I did not actually complete any of these games, if completion is notated by a decently polished game that is accessible to the public. This project has provided a better idea of the sheer man hours required to make a well-rounded game that looks, sounds, and feels complete. In the past, I was much more interested in implementing game mechanics and was of the mind that if the mechanics are good enough, nobody will care what it looks like. While this may be true to an extent, to be able to compete with other games on the market, asset quality must surpass a certain qualitative barrier of entry. More than as as requirement, however, this project has re-framed game aesthetic as an art and a pleasure. Function needs form, and form needs function.  

As a result of this project and the mine field that was using Unity with Git, I became much more comfortable with using Git safely and thus confidently.  

New to me was the Agile methodology and ZenHub. All that I have read and was told about Agile it turned out to be true. Developing in sprints allows more accurate, short-term effort projection estimates that work towards a functional version of the product that can then be demoed and given feedback for. ZenHub was the perfect tool to then break the sprints down into tasks and review the time displacement of our work in the burndown charts. They were particularly helpful in breaking up a long-term project into shorter deadlines, requiring a certain amount of work be done at each deadline rather than the inevitable crunch of procrastination and Parkinson’s law. 


### Adam
Prior to this semester, I had never developed in C#, nor did I have any experience using the Unity platform to develop games. The most relevant experience I had in game development was in the introduction level computer science courses, where I was tasked with designing a Minesweeper and Chess game using Java and the Swing components for the GUI. So initially, the learning curve in this aspect was going to be steep, but I was very interested to learn as much as I could about it. 

It was interesting to see how much Unity was capable of. Unity can handle most of the physics involved with collisions between game objects and can also handle the input controls. On our end, in order to manipulate certain inputs, like when a user clicks on a tower, all we had to do is override the OnMouseDown function that’s built into Unity. 

Another area that I lacked experience in was the graphic design development that was necessary to have a comprehensible UI. Initially, I didn’t think that we were going to dive into this area as much as we did. It served as a little bonus to be able to design and polish some of the games UI features. 

Using Git was another prominent facet of the development experience. However, this was an area where I’ve had a decent amount of experience. I was familiar with most of the Git commands we used throughout this project. The only new technique that was introduced to me with this project was using the Scrum Methodology with Git & Zenhub. These tools were very easy to learn and were essential to developing the game in an organized manner. Learning all of these new tools was much easier and more enjoyable when discussing them with my teammates. 

## Software Engineering Code of Ethics and Professional Practice
As per [IEEE/CS-ACM Software Engineering Code of Ethics](https://www.computer.org/web/education/code-of-ethics)  
  
**Principle 1: Public**  
* **1.01.** Accept full responsibility for their own work  

Each teammate highlighted the amount of work they put into our final product by recording their individual work in a journal. Another way to track the amount of code that each teammate put into the software is by looking at the Contributors section in the Insights tab.

**Principle 3: Product**  
* **3.07.** Strive to fully understand the specifications for software on which they work.  

In order to fulfill the specs that our project sponsors wanted, we set up meetings with our sponsor at the beginning of every sprint to ensure that the game mechanics were operating how he wanted them to.

* **3.09.** Ensure realistic quantitative estimates of cost, scheduling, personnel, quality and outcomes on any project on which they work or propose to work and provide an uncertainty assessment of these estimates. 

When each sprint was set up, we added additional estimate costs next to each issue. These estimate's would provide us with an idea of how long it will take to complete each issue and helped us understand how much each of us could individually complete in one sprint. 

* **3.10.** Ensure adequate testing, debugging, and review of software and related documents on which they work.

Our team made a habit of reviewing one another's work. Whether it was code or documentation, we recognized the positive effects that peer review can have on the quality of the product.  

**Principles 7: Colleagues**  
* **7.04.** Review the work of others in an objective, candid, and properly-documented way.

When reviewing each others work, Slack was very useful. After a teammate pushed changes, the others would pull and begin evaluating to make sure the additions were of an acceptable design standard consistent with the theme. When making design changes to a sprite, Slack was used to send screenshots of those design changes to get approval from the other two before adding.

* **7.05.** Give a fair hearing to the opinions, concerns, or complaints of a colleague. 
 
Voicing opinions on certain features and design changes happened very frequently for our team. Each of us responded carefully to each others opinions or ideas and remained objective when viewing the opinions of each other. 

**Principle 8: Self**  
* **8.02.** Improve their ability to create safe, reliable, and useful quality software at reasonable cost and within a reasonable time.  

Following the Agile Development style ensured that we would be able to develop new features at a steady pace. Setting up sprints gave us a self-imposed deadline that we always met with close approximation.

* **8.04.** Improve their understanding of the software and related documents on which they work and of the environment in which they will be used.  

During the feasibility portion of the project, each of us spent a considerable amount of time getting used to the Unity game engine and becoming more proficient using Git. This allowed us to begin development as soon as the first sprint began.
## Teamwork Reflection
Slack, Discord, and some good, old-fashioned face-to-face communication were the mediums we used to maintain regular communication and boost our camaraderie. We had meetings and exchanged emails with our project sponsor to dynamically adapt the requirements as new questions revealed themselves.  

Slack was the primary communication tool that we used. It was very convenient for each of us as we were able to download it onto our phones and respond to questions and comments whenever we had the time to. It was also very easy to share images and videos on Slack, so if any of us had questions regarding visual designs it was very easy to understand what they were trying to describe. Discord was another effective communication tool that allowed us to talk with one another in real-time. We had one Discord session for each sprint, typically towards the end of each one. It was a very effective tool to use when we were all working on the project at the same time.  

Zenhub was another collaboration tool that allowed us to track and manage our progress. Creating accurate issues and setting up sprints early was essential to creating well-defined, segmentable goals of minimal overlap. Though our communication was regular enough  Looking back on the semester, our team delegated work efficiently and everyone put forth an impressive amount of effort into the project. Having teammates that show a mutual amount of enthusiasm into the project makes developing that much more exciting and definitely helped motivate all of us to make a great end product.

![](https://i.imgur.com/k84z49O.jpg)
_Figure 5. The Dream Team_ 


## Conclusions
By the end of the semester, we were able to accomplish designing a Tower Defense game that centers around the principles of Microbiology. At project day, it felt rewarding to hear so many people instantly recognize that this was a Tower Defense game. We were able to overcome the learning curve that new technologies such as C# and Unity presented and excel in the developmental aspect of the project. A game is either playable or it isn't, and even if it is, that does not guarantee it will be fun. This pressure to create a cohesive and entertaining experience meant that no feature could be left behind or glossed over. We have put a great deal of effort and care into the game and the responses we have received have help assure that this effort shines through in our results.

### Things we would change
Throughout the development of our game, we decided to completely overhaul our initial art styles. To begin the project we designed our the components with the intentions that are game would be 2D. Throughout the middle of the second sprint, we realized that implementing an isometric view would help set our game apart from the rest of the Tower Defense games seen on the app stores. This style also gave off the illusion that our game looked 3D. Looking back on this, it would have been best if we initially started designing our graphics to be completely 3D. 
### Keys To Success
Overall, the curriculum at GVSU geared us to excel in this type of project. One of the biggest strengths we all had when beginning this project was our ability to learn new programming languages relatively easily. Going into this project, none of us really had any experience using C#, however, since we've been trained in several other languages already, the learning curve wasn't too steep. Another area that was one of our key strengths was our ability to use Version Control effectively. Although, this strength was not reinforced much by our school's curriculum. This was a result of us all having quality individual experience with the tool. If students were trained early on in their coursework to become more proficient with Version Control systems such as Git and BitBucket, they would have a much easier time collaborating on projects with other students. 

### Future Work
All three of us are proud of the work we've put into this project so far, however, we all believe that there is more to be done. In the future, we plan on releasing several balance updates. 
* Balancing game variables to bring out the best of the mechanics
* The game should be more challenging. Improper antibiotic use should be of greater consequence
* Liver level: We have the icon, just need a map
* A scoring system so we can design a universal leaderboard
* Saving data to users phones so the unlockables don't get deleted every time they close the game
* Publishing to iOS (Merry Christmas)