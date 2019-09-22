# Updating to a stable version

If you are running VBIT2 on Windows, simply download vbit2.exe from the [latest release](https://github.com/peterkvt80/vbit2/releases/latest) and replace the existing file.

If you are using Linux you must update your local copy of the source and recompile.

Navigate to the vbit2 directory (`cd ~/vbit2`) and run `./update.sh` to automatically update to the latest source and recompile it.

If the `update.sh` is missing you should first run `git pull` and `make clean`

Restart vbit2 using `~/vbit2.sh stop && ~/vbit2.sh start`

# Updating to the latest unstable version

If you want to run the latest 'bleeding edge' version you can compile the master branch.
First ensure you are on the master branch using `git checkout master`. Then execute `git pull`, followed by `make clean` and `make`.

Finally restart vbit2 using `~/vbit2.sh stop && ~/vbit2.sh start`
