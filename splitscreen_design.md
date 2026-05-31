![alt text](Screenshot_2.png)

# An Exploration of Multiplayer Splitscreen Design

Lately, I've been thinking about ​a problem that nearly all local multiplayer games share: how do you design a game where multiple people, usually up to 4, play as separate characters while sharing a single screen?

This question has led me into a game design rabbit hole, and to my attempt to come up with own solution, while imperfect, which I'm quite proud of.

### Solution 1: Splitting the screen

The simplest and most obvious way is to just split the screen into four rectangles. The advantage of this approach is that you can pretty much treat each quarter like its own solo game, which doesn't require any fancy setups. This is also often the best solution for 3D games.

![alt text](Minecraft-Splitscreen_png-1.png)
*Minecraft | Image credit: gamerjournalist.com*

Now, the biggest issue with this approach is that we have now divided by 4 the available screen space for each player. This is fine if your game doesn't require seeing fine grain detail, but can quickly become straining on something like the tiny screen of a Switch.

Another issue that arises is that there isn't a way to directly tell where players are located relatively to each other. You could solve this issue by adding offscreen indicators or a minimap. Both are fine solutions.

![alt text](Mario_chase_screenshot.png)
*Nintendo Land - Mario Chase | Image credit: Super Mario Wiki*

*Nintendo Land*'s Mario Chase game mode (*shown above*) actually has a clever solution to this problem: every zone on the map is color-coded, which means that telling apart your mate's location is as simple as looking at the color of the environment on their screen. 

The most brilliant outcome of this line of thinking, in my opinion, is *Screencheat*: a splitscreen first person shooter where every player is invisible, so you need to sneakily look at your friends' screens to figure out their location.

![alt text](screencheat-1.jpg)
*Screencheat | Image credit: Samurai Punk*

### Solution 2: Design the game around a single screen

A more difficult but much more effective solution is to design the whole game to happen on a single screen.

*Overcooked!* is a brilliant example of this. This chaotic co-op game works wonderfully well because every information needed is on the screen at any time. There is no need for splitscreen or complex camera setups.

![alt text](overcooked.jpg)
*Overcooked | Image credit: Ghost Town Games Ltd., Team17*

Another fantastic example in this regard is *Unrailed!*. This game has players collect resources to continuously build a train track for a moving train on a never-ending map. The reason why *Unrailed!* can have a continuous map is because it's basically an autoscroller: the camera is only affected by the train's position, never the players' position.

![alt text](unrailed.jpg)
*Unrailed | Image credit: Indoor Astronaut*