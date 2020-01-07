# Updating to the latest stable version

If you are running VBIT2 on Windows, simply download vbit2.exe from the [latest release](https://github.com/peterkvt80/vbit2/releases/latest) and replace the existing file.

If you are using Linux you must update your local copy of the source and recompile.

Navigate to the vbit2 directory (`cd ~/vbit2`) and run `./update.sh` to automatically update to the latest source and recompile it. If your install is very out of date and doesn't have that script you need to `git pull` first.

If you are updating from a version earlier than 2.3.0 you should also run `./postupdate.sh` which will upgrade your installation to use the new management scripts.

Alternatively if you only use the raspberry pi for teletext and haven't updated anything for a long time it may be easier to install the latest Raspbian image to a fresh SD card and start from scratch with a clean install.