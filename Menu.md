Interactions inside Mupen64 happen primarily in its menus.

This page contains a breakdown of all menu items along with their functionality and is hierarchically structured like the in-app menus.

# File

## Load ROM...

Starts emulation with the specified ROM.

If the ROM is invalid or any other errors preventing an emulation start happen, an error dialog will be shown.

## Close ROM

Stops emulation.
 
If tasks such as movie playback, recording, or video capture are running, you will be prompted prior to confirm the close action.

## Reset ROM

Resets emulation, remaining on the same ROM as before.

## Recent ROMs

Contains a list of the most recently used ROMs, with the latest ones at the top.

The list can be frozen, which prevents it being changed, or reset, which clears all items.

## Load Latest ROM

Starts emulation with the first element in the recent ROMs list.

## Exit

Exits the program.

# Emulation

## Pause

Pauses or unpauses emulation.

## Frame Advance

Advances the emulator by one frame.

The emulator will remain paused after the frame advance operation completes and can be unpaused manually.

## Take Screenshot

Takes a screenshot of the current game view.

This operation is implemented by the video plugin and can vary in quality and stability.

## Save State

Saves a state to the current slot.

The current slot can be seen in the last segment of the statusbar and ranges from 1 to 10.

Slot-based savestates are saved to disk in the directory specified in `Options > Settings... > Directories > Use default (/save)`

## Load State

Loads a state from the current slot.

The same rules apply as for saving a state, with some additional exceptions.

If a movie is being recorded or played back, loading a state from created in another movie (or none at all) might cause a desync and requires user confirmation.

If the desired savestate was created on another ROM, loading it might destabilize the emulator and thus also requires user confirmation.

## Save State As...

Same as saving a savestate to a slot, but to a file.

## Load State As...

Same as loading a savestate from a slot, but from a file.

## Current Save State

Allows choosing the current savestate slot.
