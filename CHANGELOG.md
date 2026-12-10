# v1.4.1

### **Fixed a visual bug that caused players to appear to partially under the map sometimes when landing into a slide** (Magma Kingdom changed how diving collision boxes work which caused this bug) 

# v1.4.0

### **Updated for Magma Kingdom**

# v1.3.2

### **- Balance Changes**

- Nerfed diving into a slide resulting in 12m/s sliding speed. It now results in 8m/s to discourage dive spamming.
- Reward from dive-jumping reduced from 15.5m/s to 14m/s if starting at 8m/s.
- Capped Rocket Driver / Hunter's Rifle jump-cancel exit velocity to 35m/s (configurable) 
- Breaking a stun with spring boots no longer lets you keep your blue shield. Gold shield is kept.
- Being Frozen now pauses Stamina regeneration.
- Entering a Golf Cart now resets double jump and other things you can only do once per ground touch.

### **- Bug Fixes**

- Fixed a bug that caused players to appear to be looking in the wrong direction when aiming the Dueling Pistol.
- Fixed a bug that could leave your player model below your hitbox after diving while crouched.
- Fixed a bug that prevented you from moving freely when activating Golf Cart, Coffee, Electromagnet, Smoke Bomb, Air Horn, Spring Boots, Flash Camera, and Jumbo Burger.

# v1.3.1 

### **- Spring Boots**

- Spring Boots can now be used to break stuns, activating the boots immediately. I've added a new hotkey for this, defaulting to C, that allows you to activate Spring Boots in one button press no matter what you have equipped.

### **- Sliding**

- Players can now use/activate Golf Cart, Coffee, Electromagnet, Smoke Bomb, Air Horn, Spring Boots, Flash Camera, and Jumbo Burger while sliding, while remaining in slide position except for Golf Cart.
- Fixed an issue where landing into a slide with high vertical speed could sometimes cause the player collision box to overlap with the ground, forcing the player out and negatively impacting horizontal speed in the process.
- Fixed several other issues that were negatively impacting sliding.

### **- Reworked Stamina HUD:**

- Reworked How Gold (knockout reward) stamina is displayed: Instead of filling up into the third bar, it is appended to your normal stamina.
- A full stamina bar now has a highlighted border to signify it can be used.

### **- Adjusted Stamina Gains:**

- Chip-In's now reward 1 full gold stamina bar for the next round.
- Respawning no longer restores stamina to full. Instead, you continue regenerating stamina through the death animations.
- Gold Stamina now resets to zero at beginning of a match. It can still be accumulated through holes during a match.
- Hitting the testing dummy in the driving range now awards gold stam (for testing purposes).

### **- Bounce Pads:**

- Fixed a bug that let you dive out of a Bounce Pad with considerable speed.
- Fixed a bug that prevented full aircontrol after jump canceling out of a bounce pad launch.

# v1.3.0

### **- Fixed Major Sliding Bug:**

- A complete rework in how sliding is handled caused surface friction values from green/ruff/sand to be respected when calculating slide friction. All surfaces now act like the green for sliding. I will probably add a toggle for this later, so sliding in ruff/sand is less effective. However I think that makes it less fun, so it won't be a default.

# v1.2.9

### **1.2.9 has a major sliding bug and should not be used!**

### **- Added:**

- **Down Dash:** Double tap crouch mid air to dash down for half a stamina bar.
- **Knockout Stamina Rewards:** Knockouts that give you a speed boost also give half a bar and can fill the new gold bar.

### **- Changed:**

- **Stamina:** Stamina regen increased from 5s to 6.5s. 
- **Sliding:** Fixed a bug that reset friction every slide tick, which allowed for some ridiculous slides.
- **Collision:** Fixed some issues where the player model didn't align with its collision box.
- **Settings:** Each patch resets balance and lobby settings. Your keybinds, Assisted Air Strafing, and solo range preference carry over.
