# Gameplay Overview

## Overworld

### Overview

During overworld mode of gameplay, the player can:
    • Explore the environment.
    • Speak to NPCs for dialogue and quests.
    • Use the shop.
    • Navigate menus and upgrade the fishing hook.
    • Cast their fishing rod and enter the fishing mode.

### POV

The camera is in 3rd person and stays at a fixed overhead angle to the player character.
Movement
The player has basic lateral movement. The player may mount ledges.

### NPCs

In the environment are several characters the player may interact with, they can have dialogue with the player, give the player quests, and give quest rewards.

### Quests

There will be main quests and side quests. Quests give rewards such as money, hook upgrade schematics, and non-gameplay items. Quests usually involve catching specific fish, sometimes to specific specifications.

### Environment

The environment consists of different levels of mostly flat ground, with props and enterable buildings. The different levels will usually have ramps that allow you access.

### Shop

The shop buys fish and sells depletable resources. The shop also allows you to buy hook upgrades once you have given them the required schematic.

### UI and Menus

There will be dialogue boxes for NPCs.
* Tacklebox – Add and remove hook upgrades and bait.
* Fishing Log – Look at the fish you’ve caught and their stats.
* Inventory – Look at and organise things you have on you, such as fish you’ve caught and schematics.
* Quest Log – Look at quests you have (active, inactive, and complete).

## Fishing

### Overview

During the fishing mode of gameplay, the goal is:
* Move your fishing hook to navigate an underwater environment.
* Seek out and observe fish to catch.
* Use the hook’s tug input to catch fish.
* Retrieving the fish from a complex environment.
Once this is achieved you return to the overworld view, having caught a fish.
The player can exit fishing mode, losing anything on their hook, with a held input that fills a gauge.

### POV

This mode is viewed from a 3rd person camera following the motion of the hook with a buffer/delay. The camera can be rotated around the hook with the mouse or right analog stick.

### Movement

* The hook is constantly moving down due to gravity.
* The player can move the hook laterally with directional inputs.
* The player tug the hook with an input. If this input is held after the tug is complete, the player can pull the hook up at a steady rate.
* The player can hold an input to force the hook to sink quicker.

The movement of the hook can be influenced externally by:
* Upgrades to the hook. This can change things like lateral movement speed, acceleration and deceleration, and tug strength.
* Forces in the world. Such as water currents, magnets in the environment, and percussive blasts.

### Snagging

Once the player has spotted a fish they want, they must snag it. To do this they must:
* Enter the fish’s field of view and tug on the hook. This will draw the fish’s attention initially.
* Stay within range of where they grabbed the fish’s attention, if they move too far away the fish will lose interest.
* Tug the hook to increase the fish’s interest, doing so will bring the fish closer to the hook.
* Do not go without tugging the hook for too long, or else the fish will lose interest.
* Once the fish’s interest is full it will chase after the hook closely, tugging when it is close snags the fish.
* The snagged fish will stick to your hook like a magnet.
Once the player has snagged a fish, they may still move the hook, and potentially snag another fish, with the added difficulty of a bulky hook.

### Retrieving

Once the player has snagged a fish, they may move as normal. To truly catch the fish they must bring it back to the surface. To do this they must:
* Navigate the environment, using the raise command to bring the hook towards the surface.
* Be sure not to bump the fish on any environmental objects, as this may knock it off.
* Bring the snagged fish all the way to the surface.

### Environment

Much of the difficulty and excitement of the fishing mode comes from a detailed and complex environment.

The environment will have various obstacles that the player must traverse in order to find specific fish.

The initial space will be a shallow and broad space that has some easy to catch fish. This space will have various routes the player can take as they sink lower, that lead to unique fish.

These routes will often be blocked off by certain environmental obstacles, such as strong currents, heat, or darkness.
To traverse these obstacles the player will need to upgrade their hook in various ways, such as heavier hooks, heat resistant fishing line, and a torch.

Things other than fish can be discovered in the environment, such as upgrade schematics and trinkets.

### UI and Indication

The screenspace UI includes a gauge displaying the depth of the hook. As well as icons that appear to show you dangerous environmental effects the hook is experiencing.
There will also be text in the middle of the screen that says “Snagged!” when a fish is snagged.
The world space UI is primarily concerned with fishing. 
* The fish will flash an alert symbol when their attention is grabbed.
* The fish will flash a frustration symbol when their attention is lost.
* The fish will flash a sparkle each time the player tugs successfully in front of it.
* The fish will flash a big sparkle when it is ready to be snagged.
* The hook will flash a click spark when the fish or another object is snagged.