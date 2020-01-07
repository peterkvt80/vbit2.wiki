VBIT2 version 2.3.0 and above includes a configuration tool to manage teletext services and VBIT2 boot settings on a Raspberry Pi.

It runs automatically from the install script, and can be started at any time by running `vbit-config`.

The tool uses a keyboard based interface which can be navigated using the cursor keys and enter.

[[images/vbit-config1.png]]

When you use the utility for the first time the only option available is `Install services`. Selecting this will bring up a list of known teletext services.

[[images/vbit-config2.png]]

One of these services is [Teefax](https://www.facebook.com/teefaxText); a teletext service informally run by a number of contributors.

The selected service will be downloaded to your Pi and installed in the VBIT2 configuration.

[[images/vbit-config3.png]]

Once a service is installed the other menu options become available.

[[images/vbit-config4.png]]

The Options menu enables you to set VBIT2 to run at boot, and keep the selected teletext automatically updated. The checkboxes can be selected or cleared using the spacebar.