This is a simple tutorial for players who play in a map using the datapack.  

For players, you only have to read this page.  

## Points
|Block|Name|Usage|
|:--:|:--:|:--|
|<img src="https://cdn.jsdelivr.net/gh/katorly/Gallery001/minecraft/block/block_of_diamond.png" width="100">|Starting Point|Step on it and start a new parkour. <br>If you haven't started playing a parkour before, this will start a new parkour. If you have, this will serve as a Restart Point, resetting your parkour.|
|<img src="https://cdn.jsdelivr.net/gh/katorly/Gallery001/minecraft/block/block_of_gold.png" width="100"><br><img src="https://cdn.jsdelivr.net/gh/katorly/Gallery001/minecraft/block/light_weighted_pressure_plate.png" height="100">|Checkpoint|Step on it and set a new checkpoint.<br>Both `Block of Gold` and `Light Weighted Pressure Plate` can serve as a checkpoint.<br>This will increase your parkour level if it's a new one. If it's not, nothing will happen. After that, every time you fail (die or return) you will be teleport to where this checkpoint lies.|
|<img src="https://cdn.jsdelivr.net/gh/katorly/Gallery001/minecraft/block/block_of_emerald.png" width="100">|End Point|Step on it and finish your parkour.<br>You have to start a parkour before this.|

## Buttons
If the map maker have turned on the "ShowMenu" settings for you, you will get buttons in your inventory every time you start a parkour. These buttons aren't throwable, and will be retrieved after you finish or quit the parkour.  

See only Carrot on a Stick? Please go to our [Github release page](https://github.com/katorlys/ParkourPack/releases) and download the resourcepack corresponding with the datapack version your map is using.  
|Button|Name|Usage|
|:--:|:--:|:--|
|<img src="https://cdn.jsdelivr.net/gh/katorly/Gallery001/datapacks/parkourpack/checkpoint.png" width="100">|Checkpoint|Return to your last checkpoint. This will increase your fail count.<br>*You can also use `/trigger checkpoint`.*|
|<img src="https://cdn.jsdelivr.net/gh/katorly/Gallery001/datapacks/parkourpack/quit.png" width="100">|Quit|Quit the parkour. You'll have to confirm quitting if "ConfirmBeforeQuit" option is set to true in the config.<br>Warning: You will lose all your progress!<br>*You can also use `/trigger quit`.*|

## Triggers
If the map maker doesn't enable you to get buttons every time you start a parkour, you can use trigger commands to return to checkpoint, quit the parkour and so on.  
|Command|Usage|
|:--|:--|
|`/trigger checkpoint`|Return to last checkpoint. This will increase your fail count. If you haven't reach checkpoint, this will teleport you to the starting point.|
|`/trigger quit`|Quit current parkour. You'll have to confirm quitting if "ConfirmBeforeQuit" option is set to true in the config. Warning: You will lose all your progress!|