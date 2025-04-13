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

### ▷ Upgrades
  * WIP


### ▷ Economy
  * WIP




## ★ Commands

### ▷ /tdmap - Tower Defense Map
  * /tdmap help [page #] – Shows the list of all tdmap commands 
  * /tdmap list [page #] – Shows the list of all existing maps 
  * /tdmap create {map ID} – Creates a new map with corresponding ID 
  * /tdmap delete {map ID} - Deletes the map with corresponding ID 
  * /tdmap default {map ID} - Sets this map as the default 
  * /tdmap addwp {map ID} – Adds a waypoint to current position for mob pathing 
  * /tdmap clearwp {map ID} - Removes all existing waypoints on the map 
  * /tdmap info {map ID} - Shows all waypoints' positions on the map


### ▷ /Apply-Upgrade
  * /Apply-Upgrade {upgrade-type} {tier} - Self apply an upgrade
    * Valid upgrade types are SWIFTNESS, STRENGTH, MATERIAL, SLOWNESS, SWEEPING EDGE
      * Must be in all-caps
      * Valid tier values are 0-5




## ★ Map Creation
1. Design the map
    * It is a good idea to have a clear and distinct path from start to end: It is recommended to highlight this through usage of blocks or paths.

2. Create Map ID
    * Use /tdmap create {ID}
      * Create a new map and assign it an ID. 
    * Set this map as your default.

3. Pick Waypoints
    * Create a waypoint at the start.
    * From there, walk the path until there is a turn. Add a new waypoint.
    * Turn, and walk until the next turn again. Add another waypoint.
      * Repeat this process until the end. The final waypoint is considered the "end" where mobs that make it to there will remove hearts.

4. Verify
    * Run /tdmap info {map ID}
      * Verify the waypoints
    * Test run the map by starting a game with the map's ID
      * See where the mobs go: If it is correct, you are done! Otherwise, run /tdmap clearwp {map ID} and remake the path.