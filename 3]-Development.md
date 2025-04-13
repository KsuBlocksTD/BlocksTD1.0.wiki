# 【Development Notes】




## ★ Known Bugs
* Non-party leaders can start the game.

* Non-party leaders can ready-up
    * This can cause issues with towers doing damage (Or, a lack of any attack)

* Towers
  * Towers only work for the person who readies up
  * Party members can sell other people's towers
  * Party members can upgrade other people's towers
  * Selling a tower only returns you the base cost, not including any upgrade investments

* Upon defeat, health isn't registering as empty: The ready-upper is not technically dying
    * However, they are able to start a new game

* Players should not be invited into an on-goinggame
    * Users will not gain tools nor income, but can interfere with mobs (Income gained is entirely lost)
    * This is a nonissue on the KSU server as party members are brought to an individual proxy serverjoining the party past /gamestart do not gain tools nor income.




## ★ Incomplete Ideas
1. End Map (Partially Complete)
![IncompleteEnd](https://github.com/user-attachments/assets/f1edb74a-fd18-4e62-872c-3a16621b1061)


2. Making the slowing tower's mask transparent

3. Branching upgrade paths for towers




## ★ Compatibility
* This plugin is currently designed for Paper Servers on Minecraft Java 1.21.4 and has no current plans for other versions. 