VBIT2 version 2.3.0 and above includes a configuration tool to manage teletext services and VBIT2 boot settings on a Raspberry Pi.

It runs automatically from the install script, and can be started at any time by running `vbit-config`.

The tool uses a keyboard based interface which can be navigated using the cursor keys and enter.

### Install services

[[images/vbit-config1.png]]

When you use the utility for the first time the only option available is `Install services`. Selecting this will bring up a list of known teletext services.

[[images/vbit-config2.png]]

One of these services is [Teefax](https://www.facebook.com/teefaxText); a teletext service informally run by a number of contributors.

The selected service will be downloaded to your Pi and installed in the VBIT2 configuration.

[[images/vbit-config3.png]]

Once a service is installed the other menu options become available.

`Select service` allows you to quickly switch between multiple installed services. 

`Start/Stop vbit2` turns teletext output on or off manually.

### Options

[[images/vbit-config4.png]]

The `Options` menu enables you to set VBIT2 to run at boot, and keep the selected teletext automatically updated. The checkboxes can be selected or cleared using the spacebar.

### Sub-services

Services can have optional sub-services. Initially only the main service is shown in the list, but once that is installed the other choices will be displayed too. Only the main services will appear in `Select service`.

[[images/vbit-config5.png]]

The Ceefax service uses sub-services to allow a choice of regional pages to be added to the main national feed. Only one Ceefax region can be installed at a time through vbit-config.

### Custom services

The `Custom service` sub menu permits the installation of services that are not pre-configured in vbit-config.

Currently main services can be installed from either a subversion or git repository. Support for sub-services is planned in a future version, along with using arbitrary page directories not managed by vbit-config.