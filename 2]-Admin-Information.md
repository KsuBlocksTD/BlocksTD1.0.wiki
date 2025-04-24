# 【Advanced Admins】




## ★ Installation

### ▷ .jar Installation
1. Download the plugin as a .jar file
2. Drop the .jar file into your server's plugins folder
    * Upon server startup, the plugin should be enabled
    * If the server is already running when installed, operators can run "/reload confirm" to recompile the server and enable the plugin


### ▷ Manual Compilation
1. Compile the plugin (IntelliJ)
    * Open the project in the IDE, select the file option at the top left of the screen, select ‘Project Structure,’ then under ‘Project Settings,’ select ‘Artifacts’ 
    * Create a new artifact with the plus sign (+) at the top-left of the window, selecting it as a JAR file, also ‘From modules with dependencies...,’ and then selecting OK at the bottom right of the pop-up 
    * Change the output directory of the artifact build so it targets the server’s plugins folder, and then click OK

2. Build the plugin into the server
    * Once the correct build location is in place, again, go to the top-left of the screen and select the ‘Build’ option, and select ‘Build Artifacts...’ 
    * In the middle of the screen, a pop-up will display, showing the artifact that was created in Step 1. With this, select ‘Build,’ and wait for the building process to complete

![image](https://github.com/user-attachments/assets/ed9ea5a2-2d6d-4047-bc31-dfb43c1a6b54)


3. Run the server
    * In the server’s directory, it should now contain the desired plugin in the plugins folder  
    * Then, run the server (through the .bat file or through the server.jar with its GUI). Once the server is online, you may join it with the plugin enabled 
    * To ensure the plugin is running, type “/plugins” and it should display into the chat the plugins the server is running, in which it should display the plugin 




## ★ Config.yml
`If the value is blank or is the commented out value next to its input, it is default`

`If the value is blank and has no comment, it has no default value`

`Example: default-time: 450 # 1000`

`This means the current default time is 450, but the default value is 1000`

### ▷ Settings
  * natural-mob-spawn | motd | greet-player
    * Controls daylight: Can be disabled or given a default value
  * weather-cycle
    * Controls weather: Can be disabled or given a default value
  * natural-mob-spawn
    * Controls whether mobs can normally spawn: Has no values to ensure game integrity
  * motd | greet-player
    * MOTD and greet-player appear as the players enter the server proxy: Can be disabled or given a new message


### ▷ Spawn
  * world | x | y | z | yaw | pitch
    * Set the player's spawn location


### ▷ Attributes
  * upgrades
    * universal
      * Change the max round level or costs of all purchaseables by a factor
    
    * player
      * speed
        * Max level and cost can be changed 
      * strength
        * Max level and cost can be changed
      * Sword
        * material | slowness | sweeping-edge
          * Max level and cost can be changed
            * Slowness: Can also have changed duration or if upgrades increase duration
    * towers
      * universal
        * Change tower's upgrade strength or cost multipliers
      * basic | fast | sniper | splash | slow
        * Change the basic tower's radius, attacksp, damage, cost, and tier-one values
          * Splash: Can also have their damageAOE adjusted

  * Mobs
    * universal
      * health-multiplier | reward-multiplier
        * The health of mobs and coins can be multiplied
      * effect-radius
        * Special mobs can have the radius of their effects changed (This is discussed in Player Information under Mobs)

    * zombie | iron-golem | witch | piglin | blaze
        * Their reward values can be changed

  * Players
    * round-end-bonus
      * Players will be rewarded a bonus based on a base value and the round they are on: These values can be changed
    * attribute-multipliers
      * attack
        * speed | range | damage
          * These values can be changed to provide a multiplier effect on player's weapons
        * base-speed
          * These values change the player's movement speed




## ★ Commands

### ▷ Other Plugin Commands
  * This plugin also relies on other plugins for their commands
  * Please refer to our [resources](https://github.com/KsuBlocksTD/BlocksTD1.0/blob/master/readme.md) page to learn more about each plugin's usage and documentation
  * __Plugins ( /{usage} )__
    * PartiesAPI (party)
    * PlaceholderAPI (papi)
    * ajLeaderboards (ajlb)
    * DecentHolograms (dh)
    * LuckPerms (lp)
      * All BlocksTD command perms are registered under the 'blockstd' base perm
    * SimpleScore (sb)

### ▷ /tdmap - Tower Defense Map
  * /tdmap addbranch {map ID} {path ID}- Adds a branching path for mob pathing
  * /tdmap addwp {map ID} – Adds a waypoint to your current position for mob pathing
  * /tdmap clearwp {map ID} - Removes all existing waypoints on the map 
  * /tdmap create {map ID} – Creates a new map with corresponding ID
  * /tdmap createpath {map ID} {path ID} – Creates a new branching path for mob pathing
  * /tdmap delete {map ID} - Deletes the map with corresponding ID 
  * /tdmap info {map ID} - Shows all waypoints' positions on the map
  * /tdmap list [page #] – Shows the list of all existing maps 
  * /tdmap pathinfo {map ID} {path ID} - Shows a path's list of waypoints
  * /tdmap paths {map ID} - Shows a map's list of paths (their ID) and their total waypoint count
  * /tdmap removepath {map ID} {path ID} - Removes a path from a map
  * /tdmap setdefault {map ID} - Sets a map as the default map

### ▷ /apply-upgrade
  * /apply-upgrade {upgrade-type} {tier} - Self apply an upgrade
    * Valid upgrade types are SWIFTNESS, STRENGTH, MATERIAL, SLOWNESS, SWEEPING EDGE
      * Must be in all-caps
      * Valid tier values are 0-5 by default __- (Editable in config.yml)__

### ▷ /addcoins
  * /addcoins {player name} {coin count}
    * Gives the selected player the chosen amount of coins
    * Valid coin amounts from 1-100,000 in a single use

### ▷ /setround
  * /setround {round number}
    * Sets the current game's round number to the specified number
    * Does not have a current maximum, though the game end is generally considered to be past round 50

### ▷ /setspawn
  * /setspawn
    * By default, this location is null in config
    * This command takes the executor's exact game location, yaw, and pitch to be set for /mtd hub command
    * Once set, the server must be reloaded for this change to take effect

### ▷ /lb-reload
  * /lb-reload
    * This command is short for 'leaderboard reload'
    * This function reloads any changes made to any of the leaderboards' in their DH config file, as well as requeries the database to obtain the most up to date information
    * This command is a combination of DecentHologram's '/dh reload' command, and an instant reload of the lb's data which reoccurs by default every 3 minutes 



## ★ Map Creation
1. Design the map
    * It is a good idea to have a clear and distinct path from start to end: It is recommended to highlight this through usage of blocks or Minecraft paths.

2. Create Map ID
    * Use /tdmap create {map ID}
      * Create a new map and assign it an ID.
    * Use /tdmap setdefault {map ID}
      * Set it as the default map to begin working on it

3. Pick Waypoints
    * Create a waypoint at the start.
    * From there, walk the path until there is a turn. Add a new waypoint.
    * Turn, and walk until the next turn again. Add another waypoint.
      * Repeat this process until the end. The final waypoint is considered the "end" where mobs that make it to there will remove hearts.

4. (Optional) Add Branches/Paths 
    * If there are multiple paths for mobs to spawn, use /tdmap createpath {map ID} {path ID}
      * Update this new path with waypoints
    * If there are spots where you want mobs to deviate from an existing path, use /tdmap addbranch {map ID}
      * Update this branching path with waypoints

4. Verify
    * Run /tdmap info {map ID}
      * Verify the waypoints
      * Further information will be provided about deeper information
    * Test run the map by starting a game with the map's ID
      * See where the mobs go: If it is correct, you are done! Otherwise, run /tdmap clearwp {map ID} and remake the path.