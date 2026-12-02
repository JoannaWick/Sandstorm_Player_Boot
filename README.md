# Sandstorm_Player_Boot

This Github Repository will not longer be updated.  All future releases will occur on Mod.io.

[![Sandstorm Player Boot on Mod.io]](https://mod.io/g/insurgencysandstorm/m/sandstorm-player-boot#description)


Easy installation!

Just copy the Sandstorm_Player_Boot from the zip file to any location.  I would suggest placing it in the Steam sandstorm directory.

The double-click on Double-Click_To_Run_ME_First.bat

You are finished and Sandstorm Player Boot will start anytime you play Sandstorm.

If you are updating an existing install of Sandstorm Player Boot just copy the directory and overwrite all files.  The run Double-Click_To_Run_ME_First.bat

Run Double-Click_To_Run_ME_First.bat to update the Steam Launch Options for Insurgency Sandstorm.  If there are Launch Options currently set for Insurgency Sandstorm they will be kept and the Player Boot added to the beginning of the current Launch Options.

You are all set.  You can now use the Steam Server Browser to launch Sandstorm and join any server while keeping your mods up to date.

1. Automatically Downloads and Updates any mods that need it before the game launches.  Take less than 1 second to scan through over 100 mod subscriptions.  This displays a Download Progress for any mods being downloaded.  Avoids the Downloading Server Mods... screen on your regularly played servers.

2. Use the Steam Server Browser to join ANY Sandstorm Server and avoid using the slow, broken Server Browser in the game.  This is much faster and easier to use.  Just click on the Servers button on the Steam Taskbar to see all Sandstorm servers.  Even save your Favorites in the Steam Server Browser.  Just double-click on a server and the game will load and join the sever no waiting.

3. Will now scan any Mod Collections for Sandstorm you are following and if there are new mods added to the Collection you will be subscribed and the mods downloaded and installed.

You can Ctrl+Click or Cmd+Click to open video in a new tab

Watch the Sandstorm Player Boot Installation Video (Click Image to view)

[![Watch the Sandstorm Player Boot Installation Video](https://img.youtube.com/vi/_y3XZx0XtJU/0.jpg)](https://www.youtube.com/watch?v=_y3XZx0XtJU)

Watch the Sandstorm Player Boot Installation Video (Click Image to view)

[![Watch the Sandstorm Player Boot in Operation Video](https://img.youtube.com/vi/1NMnauhNdPM/0.jpg)](https://www.youtube.com/watch?v=1NMnauhNdPM)

Joanna Wick's Sandstorm Website (Click image to go to website)

[![Joanna Wick's Sandstorm Website](http://sandstorm.dworks.work/images/banner3.jpg)](https://sandstorm.dworks.work)

Change Log
==========

3.0.1 (2026-11-29)

    1. [FIXED] UpdateSandstormLaunchOptions.ps1: If the Sandstorm_Player_Boot directory was moved and Double-Click_To_Run_ME_First.bat run it would add another path causing the script to never launch the game.  It now scrubs any old Start_Player_Mod_Update.bat path from the Launch Options before adding a new path.
    2. [CHANGED] Start_Player_Mod_Update.bat will now always relaunch itself in Administration Mode if not initially started in Administration mode. This fixes a problem where  Steam.exe is not stopped when you run the Start_Player_Mod_Update.bat after moving the directory to a new location

3.0.0 (2026-11-29)

    1. [ADDED] Scans Player's Followed Collections for any mods in those Collections that are not subscribed by the player.  The mods are then subscribed and then downloaded and installed.  This way if a Collection as added new mod files you will be automatically subscribed and the mod installed before Sandstorm starts.
    2. [REMOVED] Verbose switch and Verbose output code
    3. [REMOVED] All unneeded display output that was left over from Mod Manager.
    4. [CHANGED] Echo to Write-Host
    5. [CHANGED] Only mods that are being downloaded will be displayed.  Mod that were not updated will be ignored.
    6. [CHANGED] Position the window centered above the taskbar

2.1.0 (2026-11-22)

    1. [ADDED] Double-Click_To_Run_ME_First.bat which executes UpdateSandstormLaunchOptions.ps1 and edits Insurgency Sandstorm Steam Launch Options to include the path to Start_Player_Mod_Update.bat.  No more cut and paste needed by the user. If Steam is running when double-clicked the script will stop Steam, update the Launch Options for Insurgency Sandstorm and then restart Steam.  If Steam is not running the Launch Options are updated and the script quits.  Steam MUST be stopped before the Launch Options are edited.  If the Launch Options are edited while Steam is running the old Launch Options will be saved back from the Cloud when you exit Steam.
    2. [DEPRECATED] Get_PathTo_Batch File.bat

2.0.0 (2026-11-11)

    1. [ADDED] You can now use Steam's Server List to join any Sandstorm Server completely bypassing the Server List in the game.  Set up your own Favorite list so the servers you always play on are handy.  Just Double-click on a server and Sandstorm will Launch and join the selected server as soon as the Main Menu in the game appears.
    2. [ADDED] If first run or an update the Start_Player_Mod_Update.bat will re-run itself in Admin mode to unblock all files.

1.2.2 (2026-10-25)

    1. [REMOVED]  Removed the Network Activity GUI as there were too many issues with Windows 11 systems.

1.2.1 (2026-10-22)

    1. [CHANGED]  Reduced the size of the window display.  Now closer to the Sandstorm Splash Screen size.

1.2.0 (2026-10-19)

    1. [CHANGED]  The Download Progress Code has been re-written.  Some people were experiencing 
                  red errors being displayed slowing down downloads.  This should fix those errors.

1.1.1 (2026-10-09)

    1. [CHANGED] There is now a unified ModList.json that is used by both Sandstorm Player Boot and Sandstorm Mod Manager
       This is stored in C:\Users\[ACCOUNTNAME]\appdata\local\JoannaWick\Sandstorm
       This way when either Sandstorm Player Boot or Mod Manager updates mods the other program will know what was updated.
    
1.1.0 (2026-10-07)

    1. [FIXED] Issues with Windows 11 window positioning and resize
    2. [FIXED] Code to add to Launch Options not being copied properly to clipboard
    3. [ADDED] When launching for the first time as Administrator all files should be unblocked
               You should only be asked ONCE if you would like to run this script.
    4. [ADDED] Network Activity Graph will open and display Download and Upload speeds
    5. [ADDED] When files are downloaded a Real Time Text Download Progress will display
               showing MB Downloaded, % Downloaded and ETA

1.0.2 (2026-09-12)

    1. [FIXED] Wrong extension and an Echo in wrong place in Get_Path_to_Batch_File.bat
    
1.0.1 (2026-09-08)

    1. [FIXED] Added check for Windows 11 for centering and positioning window 
       
