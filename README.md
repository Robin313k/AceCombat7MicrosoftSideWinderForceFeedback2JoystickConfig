# AceCombat7MicrosoftSideWinderForceFeedback2JoystickConfig
This repo stores my config file for my Microsoft SideWinder Force Feedback 2 Joystick for Ace Combat 7 because there is no native support for this controller but it is recognized by the game.

After starting this game with the Microsoft SideWinder Force Feedback 2 Joystick you will find the config file at this filepath:

Linux: /home/$USER/.local/share/Steam/steamapps/compatdata/502500/pfx/drive_c/users/steamuser/AppData/Local/BANDAI NAMCO Entertainment/ACE COMBAT 7/Config/Input.ini

Or: /home/$USER/.local/share/Steam/steamapps/compatdata/502500/pfx/drive_c/users/steamuser/AppData/Local/BANDAI\ NAMCO\ Entertainment/ACE\ COMBAT\ 7/Config/Input.ini (When using the terminal, you need to add a '\' char before any space, so you can use this path instead of the one shown above)

Windows: C:\Users\[username]\AppData\Local\BANDAI NAMCO Entertainment\ACE COMBAT 7\Config\Input.ini
(Source: https://steamcommunity.com/app/502500/discussions/0/2262438048229929860/)

The manual for the Micorsoft SideWinder Force Feedback 2 Joystick Config can be found here, which is pretty helpful when creating your own custom keybinds:
https://dn711303.ca.archive.org/0/items/MSFF2USBDUCD/Manual.pdf

More information's can be found in this steam discussion as well as another example of a config. I would still recommend mine because with this one the thrust & yaw did not work (which is also the source for the windows path, because I didn't test this on windows):
https://steamcommunity.com/app/502500/discussions/0/2262438048229929860/

Another cool tool which I used while trying to get my thrust and yaw working is jstest-gtk (available for NixOS, maybe also for other Linux Distros, maybe even Windows):
https://mynixos.com/nixpkgs/package/jstest-gtk
