## MVP

The following user story effectively explains how the MVP would be viewed from the user’s perspective:

Double-clicking the "Play Game" file produces a GUI window. This allows me to click “Start Game,” which loads up a screen that asks for a script to be input. The potential drag-and-drop inputs at this point are “aggressive” or “defensive.” I drag and drop the aggressive choice into the scripting box and press the “Play” button. The screen switches again to a top-down arena where two objects are shown. They head towards each other and begin to attack. Health bars decrease on both sides, reflecting my aggressive play style and the play style chosen by the AI. Once one of the health bars reaches zero and is empty, the screen is replaced by a screen that says “You won” or “You lost” based on whether or not my health bar was the health bar that reached zero first. I can then press the “Continue” button that brings me back to the title screen. I can repeat this process until I choose to exit the game.


## Difficulties and Scaling AI
Difficulties are also an add-on feature that would add more elements to the game. If multiplayer is not an option early on, or is not a prefered playstyle, adding difficulties would add another complexity to the AI element of the game. For example, this user story shows how the ability to change difficulties would create a more unique experience with each play through of the game.

At the start menu there is a choice for how intelligent I want the opposing bot to be. Easy mode tends to allow for a less critically thinking script to work for a victory. When I choose easy mode, fewer mistakes are made relevant and the opponent typically does not account for many of the scenarios that can occur in game. This results in simpler scripts having success. If I ever want to think more critically and to think of every possible outcome, raising the difficulty of the AI leads to more of a challenge. AI bots on the hardest difficulty typically are ready for my tactics that would work in other game modes, and tend to be one step ahead.


## Environment Manipulation
Another possible add-on feature is environment manipulation. If it were to be incorporated, environment manipulation would allow the player to click on the map and cause the environment to be impacted, benefitting the player. The following user story explains how these manipulations could benefit the player.

As the battle begins, I notice a green fountain in the map that was not there before. As I become injured, panic, and flee, my character approaches the green fountain. I click on the fountain once my character is within range and I instantly regenerate health. Unfortunately, my opponent was also close to the fountain and he is healed as well. The fountain is no longer green, indicating that clicking on it will no longer do anything. However, a flaming barrel near my opponent looks intriguing. When I click it, it explodes, dealing damage to my opponent and leaving a black crater in its place. This gives me the advantage that my bot needs in order to win the duel and exit to the victory page.


## Game-Like Features
An additional add-on feature involves the “gamification” of the application. By doing this, the game will become more entertaining by adding power-ups, taunts, and possibly more. For example, the following user story, beginning after a user inputs his or her script, explains how the program would become “gamified:” 

The two bots begin to move and battle. While my bot is fleeing, it runs into a small orb on the ground. This orb disappears and I receive a boost to my health. After exchanging a few more blows, the script that I created prior to the duel causes my robot to laugh, since my opponent has less than 50% of his original health remaining. The battle and ending screens continue as in the MVP.


## Multiplayer Mode

The following user story defines how the multiplayer mode is intended to work:

I load the game as is done in the MVP and arrive at the title screen. In clicking “host multiplayer,” I am presented with a string that I can send to another player. This player clicks “join multiplayer” and inputs my string. Once the other player clicks “begin,” the two of us are given the opportunity to input our custom script. By dragging and dropping customizable code blocks, we create our scripts and press “ready.” The game then begins on each of our screens, not necessarily in sync, and the battle begins. The outcome is displayed on each of our screens as it is in the MVP and we each then click “OK” to return to the main menu.


## Randomized Outcomes and Penalties
Randomized outcomes serve as another wonderful add-on feature. While deterministic outcomes are fun and the user has near-infinite customizability with scripting, having some randomness included in the battle could add some excitement and anticipation to the user’s experience. As an example, a user experiences the following when in the arena fighting an AI opponent:

While my bot is dueling the artificial intelligence, the ‘panic’ block of my script executes as I defined it. This allows my bot to run randomly across the map, giving me the ability to evade my opponent temporarily. I run back and strike my opponent, but am then hit again. When I am injured this time, I see a crack appear in my virtual screen! The code that I originally scripted now has a line that is struck out and is no longer being executed. This was my panic code, so I can no longer flee when I am getting low on health! However, I am able to pick up a code injection power-up in a few turns, which forces my opponent to panic and flee when he reaches a certain position in its script. This saves my life, since his attacks are disrupted!
