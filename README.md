# caroms-rpg
Builds for caroms testing
Description of settings:
DISCS: This lets you control physics related to the discs themselves.  The 5 discs are named as Striker, Coral, Gold, Violet, and Blue.  Each one can have different physics assigned to it in the submenu below.  The other menus: scatter, relay, cluster, duel - these just define initial disc positioning. 
  Mass: Changes the mass of the disc which will affect relative knockback physics
  Radius: Changes physical size of the disc
  Glide drag: Changes friction of the disc as it moves across the field (you may not notice a huge change here because there is an inertial dampener applied below a certain speed threshold to prevent discs from aimlessly floating forever after the interesting part of a shot has resolved)
  Wall bounce: how much momentum is preserved when a disc collides with a wall
  Disc bounce: how much momentum is preserved when a disc collides with a disc
SHOT AND GLIDE: These settings affect properties related to the specific disc you are shooting and how it behaves.
  Full-shot speed: defines the upper-bounds for how fast a fully-charged shot is launched
  Pull sensitivity: defines how far you have to "pull" the disc slingshot in order to hit max power
  Low-speed drag: This changes the inertial dampener
      **So, this function was added because I noticed a tendency for the discs to slowly float to a       stop for a long time following resolution of all collisions.  This value defines how aggressively the dampener applies**
    Next shot transfer: This is just a fun physics tester, it let's you define how much physics momentum is transferred from one disc to another when they collide.  100% is normal physics.  In-game, certain shots may apply MORE than the normal amount of inertial transfer.
PRESETS: This lets you save layouts you enjoy
FAVORITE CSV: This SHOULD ideally create a .csv file of all your preferred settings which I can then analyze later to help figure out what feels best for people on average, and I can update the defaults.

In-game options:
  Replay: If you hit space, the exact shot you just hit will replay from the start, but will apply any changes to physics settings.  Use this to easily view the difference that the sliders make in an identical shot. 
  Full path: Right now, there's a shot-prediction line active.  Full path should show the entire thing.  The game will probably limit the length and number of collisions.  You can also toggle that by pressing F.  The mouse wheel will change the distance of the predict-line, and the "banks" setting will limit how many bank shots are visible.  I recommend 2. 
  Paths: Should default to striker.  On striker mode, you will only see predict line for the mint disc, the one you launch. If you hit T, you can see the paths every disc will take. 
  Quick finish: Slightly deprecated, but this speeds up time after the final collision occurs in order to hit resolution faster.  Low-speed drag mostly makes this obsolete on an area with this size and friction. 
  Speed: Hit tab to double the playback speed (doesn't change disc speed)
