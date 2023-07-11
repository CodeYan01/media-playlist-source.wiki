# Installation

If you had not done so yet, see [How to install the custom OBS build?](https://github.com/CodeYan01/media-playlist-source/wiki/How-to-install-the-custom-OBS-build%3F)

1. Go to [Releases](https://github.com/CodeYan01/media-playlist-source/releases) and get the Windows installer for the version you want.
![image](https://github.com/CodeYan01/media-playlist-source/assets/65320293/420eb678-eb02-44a3-896e-394f3c858dd8)

2. Run the installer. If it warns about an unidentified author, choose Run anyway.

3. Go through the license terms in the installer and pick the OBS Studio installation path, which will be where the plugin will be installed.

![image](https://github.com/CodeYan01/media-playlist-source/assets/65320293/227ce8bf-0f8b-47c6-a757-553d92ea034b)

4. Go through the rest of the installer. If OBS Studio was open during the installation, reopen it.

# Usage

![image](https://github.com/CodeYan01/media-playlist-source/assets/65320293/d5bbeb60-7f40-4858-a3d3-0d122ba388db)

Once the plugin is installed, you will be able to add a Media Playlist Source. 

# Properties

![image](https://github.com/CodeYan01/media-playlist-source/assets/65320293/d1e82b9d-33e6-451f-a062-35d98ca6ff49)

- Loop Playlist - If on, playback will reset to the first file once the last file is reached
- Shuffle - Playback is randomized
- Visibility Behavior - the behavior of the source when it is hidden from the output.
  - Stop when not visible, restart when visible
  - Pause when not visible, unpause when visible
  - Always play even when not visible
- Restart Behavior
  - Restart playback of the current file
  - Play the first file in the playlist
- Playlist - this is where you can add, remove, reorder, or edit files, folders, and URLs in the playlist.
- Current File - shows the filename and index of the current file being played. Note that this can only update if the Properties View is reopened, or any settings are changed.
- Select File - choose a file from the playlist
- Play Selected File
