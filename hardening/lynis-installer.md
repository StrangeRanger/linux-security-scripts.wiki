# Lynis Installer

`lynis-installer.sh` is used to download a security tool called Lynis, designed to scan your system and identify parts of your system that can be modified to improve security.

Example output: 

```txt
We will now download lynis. Press [Enter] to continue.
Changing working directory to ~/ranger...
Downloading lynis...
fatal: destination path 'lynis' already exists and is not an empty directory.
Changing ownership of lynis to root:root...
To peform a system scan with lynis, execute the following command in the lynis root directory: sudo ./lynis audit system

Lynis has been downloaded to your system
```

## Change Log

<hr>

### v1.0.2

Additions

* Added error catching when attempting to download lynis

Fixes

* Fixed mistyped environmental variable from 'USER_SUDO' to 'SUDO_USER'

<hr>

### v1.0.1

Additions

* Now prompts user before performing actions

Fixes

* Fixed script not wanting to run as root

<hr>

### v1.0.0

* Initial creation
