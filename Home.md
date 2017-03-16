**# RobotleyCrue**

[Trailer](https://www.youtube.com/watch?v=ZT7_3N-Hg3A)

RobotleyCrue is a side project Ryan Sobczak and I made over the course of 5 weeks. The game is stylized as a dystopian future game in which robots have taken over. The robots have absorbed all humans except for 2 humans, Player 1 and Player 2. The Players are tasked with eradicating the robots with their laser-guitars, and reach the end of the city block.

To make RobotleyCrue more engaging, Ryan Sobczak and I came up with the idea to use xbox 360 guitar-controllers combined with the xbox 360 kinect to make an augmented reality game. The guitars would take in button presses, while the kinect would track hand motion. The way the game works is, you would hold the guitar as if it was a rifle that you were firing from the hip, and strum the guitar to "fire" it. The kinect would track your left hands' movement and aim the in-game guitar based on that movement. We spent about 3 weeks trying to get the kinect and guitar to work perfectly, but we ended up swapping control patterns to the wii sensor bar and wii guitar-controllers. Initially the wii controls worked much better, with 1 player only, it was when we tried to use the wii controls with 2 players that things started to not function properly. When we last left the game, level 1 was in a more-or-less finished state. And the wii controls work great with only 1 player, but the game is set up to always have 2 players. As both Ryan and I have other projects we are currently working on, we left RobotleyCrue in its current state, and have not touched it since November, 2016.

Inside the RobotleyCrue code you can find 3 different control schemes. Each of these works on PC, with the Kinect controls requiring the Windows Kinect SDK ([https://developer.microsoft.com/en-us/windows/kinect](https://developer.microsoft.com/en-us/windows/kinect)), and the Wii controls requiring the Wii-PC sensor bar. The other control scheme is a Microsoft PC controller, that works flawlessly, but makes the game too easy. Each of these can be found, and changed, in Player.cs. The Wii control scheme is the default enabled one.

Controls (Guitars):
Green, Yellow, Red, and Blue change weapon colors (colors must match enemy colors in order to hit them),
Strum Fires the weapon,
Whammy Bar fires a pulse grenade that kills everything in front of the player.

In order to aim the guitar, the wii-mote must be attached to the outside of the guitar. I tapped mine to the top of the guitar.

We got assistance in making the game from Thomas Harrison, who made several art pieces, and Connor Meislahn, who made the music and sound effects found in the game. 

Ryan focused on the enemies, making their movement patterns, and made the wii-controls. Ryan also made the base UI layout, which I later modified.

I made the gameplay, all particle effects, enemy spawning, main menu, xbox-controller integration, xbox kinect integration, level 1, enemy models, reflection shader, perpetual night shader, UI integration, enemy spawners (they bounce around the top of the screen and can be temporary killed to stop enemy spawns).