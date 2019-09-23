# Start
Development was started around June 9th, 2019.

# MVP
The MVP contains the most basic core game play possible and is being released to get feedback on cards and general game design from trusted friends. It was initially released on August 28, 2019.

MVP releases have _version codes_ which may not be visible to testers. After having written this page, I'll likely start using _version names_ which are more visible to end users.

## 2
September 20th, 2019. The initial release had issues with Proguard optimizing out some crucial methods.

## 4
September 22nd, 2019. Apparently I skipped 3. Fixed in this version:
* Exception when starting the app from a Google Play Games notification, because the game sprite content wasn't loaded before it tried to use it.
* Showing the correct name for the Unicorn side.
* Clearing selected character and selected card on game start (to improve testing experience)
* Exception while tapping just outside of map, but within the offset value of the tiled map layers.
* Yet another refactoring of the rendering code to allow shading of activated characters. 
