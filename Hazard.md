**Hazard is a system that gradually makes traversing the dungeon more difficult and cumbersome. This system makes the player spend more time trying to get out on unfamiliar and disorienting paths, making the player's chance of survival much less likely.**

## Components
Hazard is solely defined by its occurrence. Max hazard is effectively when all the hazard traps have been activated.
* Hazard is defined using [Rates](https://github.com/FamroFexl/DeckedOut/wiki/Rates). 
* Hazard has a minimum and a maximum which determine how many commands will be run.
* Hazard block stops hazard from being activated.

## Operation
Effectively, if you have three paths, and you want 1-2 of them to be closed off when their Hazard activates, you would set the minimum number to 1 and the maximum number to 2. In the Hazard's rate, you would input the commands that will perform the closing of the paths. These commands may, for instance, fill a space with a redstone block that activates some redstone and closes a path. Then, when the hazard activates, 1-2 of the three doors will shut.