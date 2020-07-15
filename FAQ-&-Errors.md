#### Is LeagueBot free?

* This league of legends bot will is totally free and opensource. 


### The bot is walking around botlane without casting spells or following minions / attacking enemies.

* Download GIMP
* Go ingame, make your way to ally minions, enemy minions, enemy character
* Press PRT SCR on your keyboard
* Start GIMP, press CTRL + V
* Crop out a few pixels (8x4 resolution of the screenshots) [such as shown here](https://i.imgur.com/OjAovrb.png)
* Export all the images to `Binaries\Images\Game\[imagename].png`
* Restart bot and game
* Note that the bot console window now should display several green messages saying `<DETECTION>`, if you have successfully cropped the screenshots. If not, repeat from the beginning.


#### The bot is stuck at `Waiting for the game to load` or `Finding Match` what can i do ?

* Ensure that you have completed all of the client configuration steps [here](https://github.com/Skinz3/League-Of-Legends-BOT/blob/master/Readme.md#installation). 
* Remember your client has to be in **English**
* Start a game, `Options->Interface` and click `restore defaults`
* `Options->Video` and `Restore defaults`


#### How can i choose my champion when i start a coop game ?

* When launching the bot, a file called champlist.txt will be generated. Fill this list with champion names, one per row, and max 3 champions.


#### Bot warning: `Unable to set league of legends settings. (Probably due to permission restrictions.)`

* Try to run LeagueBot as administrator.
* If that doesn't solve the problem set your league settings manually:
* In `Options->Video` Set **Resolution** to `1024*768` and **Windowed mode* to `Windowed`
* In `Options->Interface` click `Restore Defaults`


#### "Failed to find `liblept1753.dll`"

* Install C++ redistributables 2015-2019.


#### Bot not attacking minions/heroes?

* Attach player attack move to `a` in the in-game settings.


#### Other tips:

* The bot is not compatible with **Windows 7** yet, and your client needs to be in **English**
* If the bot is still stuck please `#developer` on discord ! 