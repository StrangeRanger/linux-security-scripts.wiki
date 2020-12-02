# Introduction

`lynis-installer.sh` downloads a security auditing tool called [Lynis](https://github.com/CISOfy/lynis), designed to scan a system and identify security issues, and provides recommendations on how to better secure it. Lynis, unless an error is encountered, will always be downloaded to the user's root directory (`/home/USERNAME/`).

Example output:

```txt
We will now download lynis. Press [Enter] to continue.
Changing working directory to '/home/ranger'...
Downloading lynis...
Cloning into 'lynis'...
remote: Enumerating objects: 12977, done.
remote: Total 12977 (delta 0), reused 0 (delta 0), pack-reused 12977
Receiving objects: 100% (12977/12977), 6.56 MiB | 25.34 MiB/s, done.
Resolving deltas: 100% (9559/9559), done.
Changing ownership of lynis to root:root...

Lynis has been downloaded to your system
To perform a system scan with lynis, execute the following command in the lynis root directory: sudo ./lynis audit system
```

## Change Log

### v1.0.3 - 2020-12-01

#### Changed

* Changed some of the output text
* Changed commenting style

#### Fixed

* Added missing variable to 'echo', causing text color to stay cyan

<hr>

### v1.0.2 - N/A

#### Added

* Added error catching when attempting to download lynis

#### Fixed

* Fixed mistyped environmental variable from 'USER_SUDO' to 'SUDO_USER'

<hr>

### v1.0.1 - N/A

#### Added

* Now prompts the user before performing actions

#### Fixed

* Fixed script not wanting to run as root

<hr>

### v1.0.0 - N/A

* Initial creation
