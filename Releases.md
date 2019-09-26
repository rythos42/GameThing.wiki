# MVP
The MVP contains the most basic core game play possible and is being released to get feedback on cards and general game design from trusted friends. 

## 1.05
September 25th, 2019. 
* Renamed "Start as Spaghetti" button to "Start as Tester" because it was a dumb and confusing name.
* Added game log entries to the data to keep track of what happened in the game.
** Have not yet added a UI to view this, had other priorities.
* Added a test mode flag so the game can be played hot seat
* Increased character base health to 7
* Preventing condition cards from being played if the condition is already on the target character.

The last two updates came out of a play session where I one-shot a couple opponents, and had one character with 9 strength. 

## 4
September 22nd, 2019. Apparently I skipped 3. Fixed in this version:
* Exception when starting the app from a Google Play Games notification, because the game sprite content wasn't loaded before it tried to use it.
* Showing the correct name for the Unicorn side.
* Clearing selected character and selected card on game start (to improve testing experience)
* Exception while tapping just outside of map, but within the offset value of the tiled map layers.
* Yet another refactoring of the rendering code to allow shading of activated characters. 

## 2
September 20th, 2019. 
* Fixed issue whereby Proguard had optimizing out some crucial methods and the game was not playable through GPG.

## 1
August 28, 2019. Did not work at all. 

# Start
Development was started around June 9th, 2019.
