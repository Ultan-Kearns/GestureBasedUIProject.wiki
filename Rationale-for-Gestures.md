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

## Gesture implementation
### Starting research
To start with I heavily researched many speech recognition libraries in Python and came across this one:  [Speech recognition library python](https://pypi.org/project/SpeechRecognition/)  this library allowed me to use the Google Cloud Speech API which was able to discern what the user had said.  
This library was a bit of a hassle initially as my Linux computer said that there was no default microphone on the laptop so I had to check all the hardware and everything and ensured it was all working the issue was with me not using the sudo command before running the app.
After many headaches setting the library up and installing dependencies such as PyAudio once I got into the coding implementation of voice commands I found the speech recognition library very easy to use and it was very intuitive.
### Coming up with voice commands
Throughout development of this application voice commands were something I was very worried about, I had to consider many things such as: Were the voice commands I was using intuitive? Were they simple and memorable? Were they detected easily by the voice recognition software?  I found this very hard at first but slowly I began to come to the realization that most people will just say what they see on the screen or some combination for example they may say: "I want to play a game" or "Play this game" or something including game, that is why I decided to just search the commands inputted by the user for certain keywords pertaining to the app.  The voice commands work very well and I have tested the app rigorously and can say the app tends to get my vocal inputs right about 95% of the time, it does seem to detect some words easier than others which is to be expected and it may have issues in loud environments and with certain accents.
### Where to use this app
+ In quiet environments - DON'T USE IT IN LIBRARIES THEY GET VERY TRIGGERED
+ In moderately noisy environments
+ Anywhere there isn't too much noise interference
### Where not to use this app
+ In extremely loud places - canteens, college etc. (Also I scared some people by screaming at my laptop in public)
## Notes
+ This app requires internet to use the speech recognition library
+ This app was made using the kivy graphics library for python