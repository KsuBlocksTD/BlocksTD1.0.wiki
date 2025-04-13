# 【Development Notes】




## ★ Known Bugs
1. Non-party leaders can start the game. 

2. Players joining the party past /gamestart do not gain tools nor income. 
    * They can, however, interact with the mobs and take that income from the main party members (Distribution does not occur) 
    * This will likely be a nonissue once hosted on the KSU server as the party is brought to an individual proxy server hosting the game 

3. Party members disconnecting midgame kills all wave mobs but the game continues.  

4. Party members actively leaving the party does not redistribute coins nor correctly adjust the income distribution ratios. 
    * Technically, if a player leaves the party, the economy does not increase the coin gain, 
    * However, if a player joins the party again, it does change the income distributions ratios by another count of +1 player. 
    * This may also be a nonissue once hosted on the proxy server: They wouldn't be able to rejoin




## ★ Incomplete Ideas
1. End Map (Partially Complete)
![IncompleteEnd](https://github.com/user-attachments/assets/f1edb74a-fd18-4e62-872c-3a16621b1061)


2. Making the slowing tower's mask transparent

3. Branching upgrade paths for towers




## ★ Compatibility
* This plugin is currently designed for Paper Servers on Minecraft Java 1.21.4 and has no current plans for other versions. 