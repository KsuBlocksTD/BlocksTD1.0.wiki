# 【Development Notes】




## ★ Known Bugs
* Party
  * Non-party leaders can start the game.
  * Non-party leaders can ready-up
      * (__FIXED__) This can cause issues with towers doing damage (Or, a lack of any attack)
  * (__FIXED__) The person who readies up is considered as playing the game, but party members do not
      * Towers only work for the person who readies up
  * (__FIXED__) Upon defeat, only the person who readies up is considered on a loss: Everyone else does not reset
      * Sometimes, upon defeat, health is not registered as empty: The ready-upper is not technically dying
  * Players should not be invited into an on-going game
      * Users will not gain tools nor income, but can interfere with mobs (Income gained is entirely lost)
      * This is a nonissue on the KSU server as party members are brought to an individual proxy serverjoining the party past /gamestart do not gain tools nor income.

* Towers
  * (__FIXED__) Party members can sell other people's towers
  * (__FIXED__) Party members can upgrade other people's towers
  * (__FIXED__) Selling a tower only returns you the base cost, not including any upgrade investments

* Mobs
  * Enderman sometimes teleport off the map upon being attacked
    * (__REWORKED__) Enderman have since been replaced with silverfish

* Game
  * (__FIXED__) Upon defeat, health isn't registering as empty: The ready-upper is not technically dying
      * However, all game data is properly handled, and they are able to start a new game as expected




## ★ Work In Progress
* Commands
    * (__FIXED (via LuckPerms Plugin__) Ensure all non-necessary-commands are properly restricted to admin/op players

* Party
    * If the party leader leaves the game, it should take the other players out of the game as well
    * If the non-leader players leave the game, the towers should go to the owner and they should be unable to leave the party at all without also leaving the game
    * All /party commands should be hidden/unusable for non-op players
      * (__CHANGED__) All /party commands are hidden as of now, but not unusable
      * /party subcommands: <help>, <create>, <accept>/<deny>, <invite>, <info>, 

* JavaDocs
    * We plan on working and creating a JavaDocs for our plugin (Expected to be complete on the week of April 14th)

* One-Time Consumables
    * We are considering have one time consumables, such as potions (slowness, harm, etc) that the player can buy and use.



## ★ Incomplete Ideas
1. End Map (Partially Complete)
![IncompleteEnd](https://github.com/user-attachments/assets/f1edb74a-fd18-4e62-872c-3a16621b1061)


2. Making the slowing tower's mask transparent

3. Branching upgrade paths for towers

4. (__ADDED__) Viewable leader-board system in hub area

5. Flying Mobs & Ranged Weapons (Bow/Crossbow for the Player)


## ★ Compatibility
* This plugin is currently designed for Paper Servers on Minecraft Java 1.21.4 and has no current plans for other versions. 