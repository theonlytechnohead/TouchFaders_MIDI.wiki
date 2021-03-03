You need:
* A USB to MIDI adapter / cable/ interface (to make the PC talk to the console)
* A computer
* A wireless LAN network
* Mobile device(s) with the [TouchFaders mobile app](http://github.com/theonlytechnohead/TouchFaders_APP) installed (for Android only currently)
  * Conversely, you can create your own compatible app that uses my protocol, zerOSConf, for configuration, and OSC for mixing

Once that's all done, follow the below steps:
1. Connect the computer and console, using the MIDI ports on the console
1. Enable MIDI SysEx on the console
    1. In the __DISPLAY ACCESS__ section, press the __[SETUP]__ key repeatedly to access the __MISC SETUP__ screen
    1. Move the cursor to the __MIDI SETUP__ button, and press the __[ENTER]__ key to access the __MIDI SETUP__ window
    1. Use the __[INC]__ and __[DEC]__ keys or the __data wheel__ to change the *PORT/CH* field to __'MIDI'__ for both *Tx* and *Rx*
    1. Set an appropriate device ID (1 - 16) in the field below the port selection. Please use the same ID for both *Tx* and *Rx*
    1. Move the cursor to the *Tx* and *Rx* buttons, toggling each so that the __'Parameter Change'__ *Tx* and *Rx* buttons are lit, and all other *Tx*, *Rx*, and *ECHO* buttons are dark
1. Open the TouchFaders MIDI program on the computer
1. Select the appropriate MIDI ports from the 'MIDI input device' and 'MIDI outuput device' comboboxes
1. Click 'Start MIDI' (or press the 'S' key). The app will now sync with the console. Please wait for the progress bar to complete before trying to do too much other stuff!
1. Open the [TouchFaders mobile app](http://github.com/theonlytechnohead/TouchFaders_APP) on the mobile devices, and select the computer's hostname to initiate a connection.
	* If the automatic discovery isn't working, try restarting the app, by closing it completely, and reopening it. If this still does not find the computer, a manual connection via IPv4 address is possible, but you *might* want to check your network at that point...
1. On the [TouchFaders mobile app](http://github.com/theonlytechnohead/TouchFaders_APP), select the appropriate mix
	* If you select a mix, and something doesn't look right, press the 'O' key in TouchFaders MIDI to resync OSC devices
1. You're done!