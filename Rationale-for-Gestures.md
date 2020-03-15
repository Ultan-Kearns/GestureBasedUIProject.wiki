# Rationale for Gestures used

## Why voice input?
Simon is a memory based game where the user must memorize patterns of colors and repeat the pattern, so I was thinking to myself why not get rid of the tedium of pressing the buttons and instead use vocal input?  Since Simon only has a limited number of colours(red, blue, green & yellow) it was very simple to implement vocal commands that were intuitive, memorable and easy to understand as most people can tell colours apart(my apologies if you happen to be colour blind).  I also thought that some people may love to play games like Simon but due to having disabilities they may not be able to interact with a keyboard and mouse which is another reason why I figured vocal inputs would be in many ways superior to physical inputs.

## Rationale for Commands
For the menus the following voice commands are used:
+ quit, exit or close - These commands exit the application were chosen because it is intuitive and expected that these commands would close the app
+ Play, start, and game - These commands start the game and are again intuitive as the button displayed to the user literally say "play game" so pretty much anyone can figure these out
+ Developers or credits - These commands show the developers of the application being myself and Paul
+ level, change or difficulty - These commands redirect the user to the difficulty screen and allow them to choose which difficulty they want the game to be

All these commands search the string given by the users vocal input for the keyword, for example say I said the following sentence: "pasta, spaghetti, play" the application throws away the words "pasta" and "spaghetti" and starts the game anyway.