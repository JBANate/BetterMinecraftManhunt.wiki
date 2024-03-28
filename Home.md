# Customisation
> This wiki will only have customisation options and where to modify them, as you already have setup in the readme.

There are a few values you can change in the datapack. I would recommend using Visual Studio Code with mcfunction add-ons, but this isn't necessary. Regardless, you will have to edit the files inside the folder to change values.

With Visual Studio, open the folder containing pack.mcmeta.

With Notepad or notepad++, simply open the folder and navigate to data.

You are now ready to start editing

## Preparation phase
> Files for preparation phase: admin:start, game:countdownend, game:tick, game:start

### Timer
The first value we can modify is the timer. The default is 45 seconds, or 900 in-game ticks. A second is equal to 20 ticks, so simply multiply the amount of time by 20 and use this value.

Navigate to start.mcfunction and find the line "scoreboard players set @a Countdown 900" and change this value. You can also change the text in the line above to state the correct amount of time.

![image](https://github.com/JBANate/BetterMinecraftManhunt/assets/70804078/c57105e8-de1f-4909-95f2-06cdf793949d)


After doing this, modify load.mcfunction. You will have to change the values after "bossbar add countdown "Preparation Phase Countdown" and before "bossbar set minecraft:countdown visible false"

Change "bossbar set minecraft:countdown max 900" to match your previous value, and if you want, change the color to something you like. The default is red.

![image](https://github.com/JBANate/BetterMinecraftManhunt/assets/70804078/5a25d078-5159-4d32-83e2-4d950e340189)

The value of the max must match the amount in countdown, or it will cause issues with the time display.

> DO NOT MODIFY COUNTDOWNACTIVE, MINECRAFT:COUNTDOWN, VISIBLE, OR ANYTHING NOT MENTIONED ABOVE

### Starting gear for hunters
> Files: game:countdownend

![image](https://github.com/JBANate/BetterMinecraftManhunt/assets/70804078/9fe182a1-79b2-4dcc-9a5d-0f32c96b9dc4)

This entire section has gear options. Remove the # at the start of all the lines, and replace each slot with the item of your choice. The names should be self explanatory, note that hotbar.0 is the first slot while hotbar.8 is the last.

## Player values
> Files: game:tick, game:countdownend, game:teleportsuccess

There are a few values we can change here. The first one is the proximity detector. By default it is set to 50, you can change this in tick.mcfunction by modifying these values.

![image](https://github.com/JBANate/BetterMinecraftManhunt/assets/70804078/3536d981-05ee-4205-b8a8-2d9cbee869c4)

With these values, runners will sense hunters 45 blocks away while hunters will sense runners 60 blocks away.

The second one is glowing. You can find this in tick.mcfunction again.

![image](https://github.com/JBANate/BetterMinecraftManhunt/assets/70804078/8b32e6af-f921-49cc-8ca2-50ff9d96ba4b)

It is simple. Remove the # in front of the first line for hunters to be highlighted, second line for runners, or both for both.

The last value we will modify in tick.mcfunction is the death count. It is set to 2, change this in this line:

![image](https://github.com/JBANate/BetterMinecraftManhunt/assets/70804078/0ceac2b1-6918-4c4e-8cdb-9109e7b58105)

Next, let's go to countdownend. This is where we can set the uses for the teleport for each hunter.

![image](https://github.com/JBANate/BetterMinecraftManhunt/assets/70804078/9239be6e-a4c8-454e-9dce-0de73cf8ce09)

Simply modify the line with UseCount. It is set to 4, meaning you can use it 4 times. DeathCount should always be 0 here.

Also in this file, you can modify the world border and initial spread.

![image](https://github.com/JBANate/BetterMinecraftManhunt/assets/70804078/f166d66e-6185-49b3-b72f-b111fb4bd064)

worldborder set <value> 1 will set world border size while execute at @r[team=Runners] run spreadplayers ~ ~ 10 80 under 125 false @a[team=Hunters] can spread the players. Change the max value of 80 here to whatever you want. DO NOT modify under 125 or this will cause issues with the nether roof.

Lastly, the teleport features can be modified in teleportsuccess.mcfunction. 

![image](https://github.com/JBANate/BetterMinecraftManhunt/assets/70804078/ac31a29b-602a-4b34-a45e-813db93f6382)

Add or remove glowing on teleport here, by removing the #. The first one gives the targeted runner glowing while the second gives the hunter who is teleporting the effect. By default the values are set to 10 seconds and 45 seconds, you can change that too.

![image](https://github.com/JBANate/BetterMinecraftManhunt/assets/70804078/427dcde8-8061-43f5-b5bc-4424dbdda828)

Again, you can change the spread of the teleport here.

# End
> Files:

For now this is all that can be changed.