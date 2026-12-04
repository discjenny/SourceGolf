# ❤ Source-Like Golf ❤

- This mod aims to bring the fun of Valve's Source Engine movement to Super Battle Golf!

If you're looking for people to play this with, feel free to join the [Discord Server!](https://discord.gg/k9zMU7masu)

![gameplay vid](https://i.imgur.com/TS1HXSC.gif)

*❤ All clients must have the host's version of the mod or they will be kicked after 60 seconds. An optional chat message can be enabled to alert people without the mod. ❤*

## Movement

### - **Air strafe:** Turning steadily mid air gains momentum.

❤ *Normally in source games you need to let go of W and press a/d in the direction of your turn in order to gain the momentum. To make this mod more fun I've added an `Assisted Air Strafing` toggle (configurable per player in their normal in-game settings) that will allow you to gain the benefit of air strafing properly just from holding W and moving your mouse* ❤

![screenshot of assisted air strafing setting](https://i.imgur.com/otU3uSE.png)

### - **Crouch / Slide:** Hold crouch while moving at or above 8m/s to slide. 

❤ *Sliding reduces ground friction and allows you to carry momentum. Landing into a slide from airborne reduces ground friction even further. Also works downhill regardless of speed* ❤

![crouching sliding example](https://i.imgur.com/LXljwvU.gif)

### - **Dive Jump:** Jump after diving to gain a small boost of speed and regain air control.

❤ *Then crouch airborne to land into a slide and preserve your momentum! (works when diving out of golf carts)* ❤ 

![example movement clip](https://i.imgur.com/mV6Zqt7.gif)

### - **Double Jump:**

![double jump example gif](https://i.imgur.com/7XSGSLi.gif)

### - **Down Dash:** Double tap crouch mid air to quickly dash downwards (costs half a stamina bar)

![down dash example](https://i.imgur.com/etxURE4.gif)

### - **Spring Boots Recovery:** Spring boots can be used to break stuns, activating them immediately. This is on C by default but can be rebinded to another key.

![stunbreak](https://i.imgur.com/jLWeZnQ.gif)

# Stamina

The first two bars refill at one bar every 6.5 seconds by default. Jumping out of a slide, dive, or weapon launch costs one bar. So does a double jump. Regular jumps and dives are free. Down Dashing costs half a bar.

A third gold stamina bar can be filled by knocking out other players (half a bar) or getting 35m+ chip ins (full bar). If your gold bar is full, it gives you regular stamina if you have room for it.

![chip in golf example](https://i.imgur.com/TdFpeYb.gif)


# ❤ Free Tips ❤

*more coming soon...*

### - **Double Dive Jump:** Considerable Height can be attained with 2 stamina bars by jumping, diving, and then quickly dive-jumping and double jumping back to back

![dive double jump](https://i.imgur.com/sPrHumr.gif)

### - **Combining Everything:** Dive jump into a late double jump to cross large gaps

![gameplay vid 2](https://i.imgur.com/7FzUhkG.gif)

### - **Rocket Driver jump:** You can 'dive jump' out of Rocket Drive and Hunter's Rifle, or any time the speedometer is green

![evidence](https://i.imgur.com/ZCSUWvg.gif)

### - **Use your movement to more easily grab items / block people after you know you've finished!**

![quick item grab](https://i.imgur.com/lay7Mo1.gif)

![deny martydom](https://i.imgur.com/eAQXbl3.gif)

### - **T-Bagging is now possible!**

![tbag clip](https://i.imgur.com/dAzBAXj.gif)

## Settings

### **WARNING:** Each update of SourceGolf overwrites these settings because they often come with small balance changes. If you wish to preserve your custom settings, please them back them up. Only the host needs to worry about this. Personal settings such as keybinds and air strafe assist toggle are preserved through updates.

Launch the game once, then close it. In r2modman, open **Config editor** and select `golfmods.sourcegolf.cfg` to almost any setting involved in the mod.

## Extras

- **Free look.** Hold **X** to look around and release to recenter. You can change the button in **Settings → Controls**.


## Installation

**With r2modman**

1. Open r2modman, select **Super Battle Golf**, and choose a profile.
2. Under **Online**, install **SourceGolf** by **discjenny**. r2modman installs BepInEx automatically.
3. Click **Start modded**.

**Manual installation (Windows)**

1. Close the game. In Steam, right-click **Super Battle Golf** → **Manage** → **Browse local files**.
2. If BepInEx is new to this install, [download BepInExPack](https://thunderstore.io/c/super-battle-golf/p/BepInEx/BepInExPack/) and unzip it. Copy the **contents** of the inner `BepInExPack` folder into the game folder. `winhttp.dll` should sit beside `Super Battle Golf.exe`.
3. Download `SourceGolf-<version>.zip` from [Releases](https://github.com/discjenny/SourceGolf/releases). Copy `BepInEx/plugins/SourceGolf.dll` from the ZIP into the game's `BepInEx/plugins` folder, replacing the old DLL if prompted.
4. Launch the game from Steam.

## Bug reports

[Report a bug on GitHub](https://github.com/discjenny/SourceGolf/issues/new). Tell me what happened and how to make it happen again.
