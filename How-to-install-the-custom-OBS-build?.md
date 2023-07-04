In order for the playlist to not restart from the first file whenever settings are changed, this [custom OBS build](https://github.com/CodeYan01/obs-studio/releases/tag/29.1.3-pr8051) is needed. However, I can not provide a Windows installer (other than the zip).

## Backup

Before proceeding with any of these installation steps, please back up your scene collection in OBS by clicking `Scene Collection > Export`.
![image](https://github.com/CodeYan01/media-playlist-source/assets/65320293/5351b264-7594-4add-83a4-3f308f307723)

You can then select where to save the backup.

To restore the backup, just click `Scene Collection > Import` and select the backup file.

## Install as a portable installation

A portable OBS installation saves the OBS profiles and scene collections to the same folder as the OBS folder, which means that existing profiles and scene collections in the normal OBS installation will not be used, as if you made a new user. Download [obs-studio-windows-x64-4c46db596.zip](https://github.com/CodeYan01/obs-studio/releases/download/29.1.3-pr8051/obs-studio-windows-x64-4c46db596.zip). Right click the zip, then extract the contents.

![image](https://github.com/CodeYan01/media-playlist-source/assets/65320293/38ee394f-1e14-4e1f-aabc-1dfa8f1e058b)

Inside the zip, there is another zip. Repeat the extraction process.
![image](https://github.com/CodeYan01/media-playlist-source/assets/65320293/9c07cabd-421b-47f8-a84d-3e0445105f8e)

**IMPORTANT**: Next, open Notepad and save it with the filename "portable_mode.txt" (keep the contents empty), in the obs-studio folder.
![image](https://github.com/CodeYan01/media-playlist-source/assets/65320293/17e292a6-9433-4df0-8118-fa1fd1f7831a)

### Note: If you run OBS without this file, it will use the existing scene collections but without the other plugins you have already installed, which can cause you to break your setup. If you manage to break it, you can import your backup.

Then, open the `bin\64bit` folder, and right click 'obs64.exe', and click Create Shortcut.
![image](https://github.com/CodeYan01/media-playlist-source/assets/65320293/a8b6dff5-0bd3-444a-a4e0-5ccca904539e)

You can double click that shortcut to run the program, and you can move that shortcut anywhere you want. 
If you prefer, you can also move the created folder anywhere you want.

## Overwrite an existing installation

This basically applies an update to your existing OBS folder, so you would be able to access your existing profiles and scene collections.

Follow the downloading and extraction steps above, then simply copy the "bin", "data", and "obs-plugins" folders to the existing OBS installation, overwriting the contents of the folder.

Should you wish to revert to the original OBS version, you can simply re-run the official OBS installation.
