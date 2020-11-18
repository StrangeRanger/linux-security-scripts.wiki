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

### v1.0.3

Changes

* Fixed/updated some of the output text

<hr>

### v1.0.2

Additions

* Added error catching when attempting to download lynis

Fixes

* Fixed mistyped environmental variable from 'USER_SUDO' to 'SUDO_USER'

<hr>

### v1.0.1

Additions

* Now prompts the user before performing actions

Fixes

* Fixed script not wanting to run as root

<hr>

### v1.0.0

* Initial creation
