



Borderland-Plugin Overview
Borderland is a Minecraft server plugin (Paper 1.x compatible) that implements a multi-stage game with tasks, puzzles, and interactive elements themed around the “Alice in Borderland”/“Squid Game” style. The plugin’s main components include game management (lobby/arena setup and control), various minigame tasks (Tugas), a doll/puppet system (“Boneka”), a CCTV monitoring system, and optional voice-chat integration. It uses Bukkit/Paper events extensively (player join/quit, chat, commands, item use, etc.) to manage gameplay. The plugin is written for Paper API version 26.3 (Minecraft ~1.21), and is packaged with no additional hard dependencies; it has a softdepend on the “voicechat” plugin (Max Henkel’s VoiceChat) for voice-muting features. All commands and features are defined in the plugin’s code and plugin.yml. Any items not explicitly documented in the source (code or resources) are noted as such below.

Installation: Install like any Bukkit/Spigot/Paper plugin by placing the Borderland-Plugin.jar into the server’s plugins/ folder and restarting. This will generate the default config and assets (e.g. a poses.yml file). (The uploaded JAR is version 1.0.4 per its plugin.yml.) Ensure the server’s Minecraft/Paper version matches the plugin’s API version (Paper API 26.x). If using voice-chat features, also install the VoiceChat plugin (this is optional).

Main Features:

Game arena management: The plugin allows setting up a game arena with /borderland setarena (for example, defining the playfield). There are preview modes (/borderland preview to show the setup, /borderland unpreview to cancel) and commands to start or stop a game (/borderland start, /borderland stop). Players can join and leave the game via /borderland join and /borderland leave. Many arena-related options exist (see commands below).

Custom tasks (minigames): The plugin supports several predefined “tasks” (minigames) that players must complete. The available tasks include Reactor, Cable, Scanner, Generator, Elektrik (electric), Panah (archery), and Masak (cooking). Administrators can add or remove tasks and view info via the /task command. During gameplay, the plugin manages task interactions (e.g. handling lever switches, inventory puzzles, shooting arrows, item consumptions) using event listeners. Tasks have their own spawning, completion checks, and scoring logic coded in Tugas.java.

Doll/Puppet (“Boneka”) system: The plugin can spawn a custom doll entity (often used for Red Light/Green Light style games). The /boneka command lets you create or delete a doll and adjust its pose or skin. The plugin includes a resource file poses.yml containing hundreds of predefined poses (identified by name, e.g. “gojo”, “madara”, “glasses”, etc.) and a default list of player skins (skins: ["syainel","riftwyrm",...]). Using /boneka pose <name> <pose> spawns a doll named <name> in the specified pose. The /boneka delete subcommand removes the doll. The /boneka skin subcommand (no arguments in usage) likely opens or cycles through skins for the doll. (These features come from the code in Film.java and the poses.yml data; no official documentation was found, so details like exact usage of “skin” are inferred.)

CCTV monitoring: A built-in CCTV system allows game monitors or spectators to observe players via camera angles. The /cctv command manages this: /cctv setup initializes the system, /cctv set <1-10> assigns a camera at index 1–10 to a location or player, and /cctv hapus <1-10|komputer> deletes a specific camera (by number) or the central computer. The plugin listens for player interactions (PlayerInteractEvent, InventoryClickEvent, etc.) under the Cctv class to implement camera selection/viewing. (The exact CCTV behavior is implemented in Cctv.java.)

Scoreboard and other effects: The plugin tracks “alive” players and status effects (poisoned, drunk, etc.) to manage game rules. It can mute players out of turn (using a Paper scoreboard objective via a NamespacedKey called "mode" and a listener on chat/commands). It also has an Efek (effects) class to show sound cues, progress bars, or other visual/sound effects when tasks are in progress or completed. For example, Efek.bunyi(player, sound, volume) plays a sound, and Efek.progres(...) shows progress (these are triggered during tasks or events).

VoiceChat integration: If the Max Henkel VoiceChat plugin is present, Borderland registers a voice-chat listener (Suara.java) to mute/unmute players automatically. This typically mutes a player’s voice when they are “dead” or out of turn (the code has a muted set and a Suara.daftar(...) call). (Voice chat support is optional; if the plugin is absent, those features simply don’t activate.)

Lobby/Waiting area: The plugin maintains a lobby set of players (in Borderland.alive), tracking who is currently in-game versus spectating or in the lobby. It handles player join/quit events to manage this list and teleport players as needed (though exact lobby mechanics are implemented in code).

Miscellaneous game elements: The plugin handles many smaller interactive elements: signs and books (SignChangeEvent, PlayerEditBookEvent), dropping items (PlayerDropItemEvent), block interactions (buttons, pressure plates via onClick, onUse), spectator teleportation prevention (onSpectatorTp), and custom inventory GUIs (InventoryClickEvent, InventoryDragEvent) for task puzzles. These are all managed in Borderland.java and Tugas.java. For example, clicking a pressure plate might start a reactor task, or clicking on an inventory item might complete a cable puzzle.

Commands (syntax and behavior): The plugin defines five commands (per plugin.yml), each with subcommands. No command aliases are listed, and no explicit permission nodes are declared (so by default these require OP or equivalent access). Below is a detailed breakdown of each command and its usage (inferred from plugin.yml and code):

/borderland – Main plugin command (Borderland game controller). Usage (from plugin.yml):

sql
Salin
/borderland <join|leave|setarena|start|stop|preview|unpreview|area|pose|tema|font|posisi|piring|hapuspiring|skip|waktu>
The subcommands include:

join: Have the player join the game queue or arena.
leave: Leave the game (return to lobby).
setarena: Define or set up the arena region/parameters (likely using a wand or coordinates).
start: Start the game (begin the sequence of tasks).
stop: Force-stop or reset the game.
preview: Preview the arena setup (spawn test mode or show indicators).
unpreview: End the preview mode.
area: (Unsure; possibly lists arena details or warps the player to the arena area.)
pose: (Ambiguous; possibly list available poses or prepare for a pose command. Note: there is also /boneka pose for dolls.)
tema: (Likely sets the game theme or scoreboard style.)
font: (Possibly sets chat or title font.)
posisi: (Indonesian for “position”; maybe sets player spawn or location positions for something.)
piring: (“plate”; likely spawns plates/items for a task – e.g. dalgona candy plates).
hapuspiring: (“delete plate”; likely removes the spawned plates).
skip: Skips the current task or round.
waktu: (“time”; probably sets or displays the game timer).
Note: The exact behavior of some subcommands (area, pose, tema, font, posisi) is not documented, but each is handled in the code (see Borderland.onCommand and related methods). For example, piring and hapuspiring correspond to methods like spawnPlates and tutupPreview. Administrators should experiment or check source code for full effects. (Commands without official docs are marked as inferred.)

/jack – Secondary command. Usage:

bash
Salin
/jack skip
The only subcommand is skip. This likely pertains to a “Giant Doll” game (sometimes called “Jackpot”) where a command skip advances to the next stage. The code for Borderland checks for /jack skip (see its onCommand). No other usage is documented.

/task – Task (Tugas) management command. Usage:

arduino
Salin
/task set <reaktor|kabel|scanner|generator|elektrik|panah|masak> | remove | list | info
Subcommands:

set <task>: Assigns or activates a specific task type. Valid task names (in Indonesian): reaktor, kabel, scanner, generator, elektrik, panah, masak. Each corresponds to a minigame puzzle.
remove: Likely removes the most recent or last task (the code suggests a “last” flag when parsing). Possibly /task remove last (the usage implies maybe an argument).
list: Lists all active tasks or available task types.
info: Displays information about current tasks (e.g. how many players have completed them).
The Tugas class implements this command, handling task setup (spawn()), progress tracking, and completion. For example, /task set reaktor might create a reactor meltdown task object in the arena.

/boneka – Doll/Puppet command. Usage:

xml
Salin
/boneka pose <name> <pose> | delete | skin
Subcommands:

pose <name> <pose>: Spawns a doll entity named <name> in the pose <pose>. The <pose> must match one of the keys from poses.yml (e.g. “gojo”, “madara”, etc.). This uses the Film class logic.
delete: Deletes the currently spawned doll (or the doll with a given name, if supported).
skin: Allows changing the doll’s skin. (Possibly opens a GUI or cycles through the preset skins.)
These features leverage the plugin’s preloaded poses (in poses.yml) and the list of default skins. The code for /boneka is in Film.java (even though the command is named “boneka”).

/cctv – CCTV management command. Usage:

arduino
Salin
/cctv setup | set <1-10> | hapus <1-10|komputer>
Subcommands:

setup: Initializes the CCTV system (likely spawns a computer display or camera base).
set <n> (where n is 1–10): Assigns the current view or player to camera slot n.
hapus <n>: Removes camera number n.
hapus komputer: Removes the entire CCTV computer or resets the system.
The Cctv class handles these; for example, clicking a block after /cctv set 1 will tie that location to camera 1. Viewers might then use a GUI to watch those feeds. (Exact mechanics require code inspection; usage above is taken directly from plugin.yml, noting that “hapus” had an angle-bracket syntax hapus <1-10|komputer>.)

Permissions: The plugin’s plugin.yml lists no permission nodes for any commands, so by default only operators (or players granted * permission) can use them. If finer control is needed, one could manually configure permissions in a permission plugin, but out-of-the-box, all commands require OP status. (VoiceChat integration may have its own permission checks per that plugin’s API.)

Configuration / Resources:

plugin.yml (inside the JAR) defines the plugin metadata and commands (as above). It declares softdepend: [voicechat], indicating it will integrate with that plugin if present. The plugin version is 1.0.4.
poses.yml – This resource file (bundled in the JAR) defines doll poses and default skins. It contains a YAML mapping where each key is a pose name (hundreds are listed, e.g. gojo, madara, glasses, etc.) and each value is an array of floating-point numbers (model coordinates). At the top, there is also a skins: [...] list of default player skin names. Server admins can edit or extend this file to add custom poses or skins.
Plugin code classes: The main Java classes (in package borderland) implement all logic. Notable classes and their roles:
Borderland (main class): Sets up the plugin (onEnable), registers event listeners, and handles the /borderland and /jack commands (as CommandExecutor). It tracks game state (which players are alive, roles, etc.) and listens to many Bukkit events (player death, item use, chat, sign changes, etc.) to enforce game rules.
Tugas: Implements the /task command (TabExecutor) and listens for events related to tasks (block clicks, inventory clicks for cable puzzles, arrow shooting/hits, damage events, etc.). Manages spawning task objectives and scoring.
Film: Implements the /boneka command and tab-completion. Manages cinematic sequences and the doll entity. Inner classes Film$Boneka and Film$Adegan are simple records to store doll state and cutscene frames.
Cctv: Implements the /cctv command and tab-completion, and listens for click events. Manages cameras and displays.
Efek: Handles special effects like sounds and progress bars during tasks.
Suara: Integrates with the VoiceChat API to mute/unmute players.
Events and Hooks: Borderland registers many event listeners (in the classes above). Key events include: player death (PlayerDeathEvent), item consumption (PlayerItemConsumeEvent), command preprocess (PlayerCommandPreprocessEvent), chat (AsyncChatEvent), sign change and book edit (for text-based tasks), item drops, teleport events, interaction events (PlayerInteractEvent, InventoryClickEvent, etc.), and entity events (projectile shooting, entity damage) for tasks. It also uses the Paper AsyncChatEvent (Paper-specific) and the custom VoiceChat event registration (EventRegistration in Suara.java). Any features triggered by events are in the code and not separately documented.

Integrations/Dependencies: As mentioned, the plugin is built for Paper (Spigot may work but the use of Paper API 26.3 suggests Paper 1.20+). It optionally integrates with the “VoiceChat” plugin if installed (via softdepend: [voicechat]). No other plugins are required. It does not appear to use economy, permissions, or other external APIs beyond Bukkit/Paper and VoiceChat.

Supported Versions: The plugin.yml sets api-version: '26.3', indicating it requires Paper 1.x with API 26 (likely Minecraft 1.21 or similar) or higher. The POM (inside JAR) uses Paper API [26.3.build,) as a provided dependency, so any Paper builds 26.3 or above should be compatible. (Behavior on older versions is untested and may fail.)

Usage Notes: - All administrative commands (setarena, task set, cctv setup, etc.) should be run from the server console or by an OP. - After installing, you may need to edit the poses.yml to tweak doll poses or skins as desired. - The plugin does not create a world or lobby by itself; you must prepare an arena region and tell the plugin via commands. - No example values or defaults (e.g. default arena or tasks) are provided in files, so initial setup is manual.

Undocumented/Custom Details: Many aspects of the plugin are only visible in the code. For example, what exactly /borderland font or /borderland tema do is not specified in any config or README, but they are checked in the code. Such commands likely set fonts/themes for messages. Similarly, exact task behaviors (timings, point values) and Boneka spawn location logic are determined by the code (Borderland and Tugas methods) and have no external reference.

Summary: Borderland-Plugin is a comprehensive minigame framework plugin. Its features – outlined in code and plugin.yml – include player management (join/leave, lobby), game control (arena setup, start/stop), interactive tasks (/task), a customizable doll (/boneka), and surveillance (/cctv). It handles many events internally and optionally interfaces with VoiceChat. The complete list of commands and subcommands is given above; administrators should refer to the plugin.yml and source code for full details. (Since no official documentation is provided, all command syntaxes above are taken directly from the plugin’s configuration and code.)
