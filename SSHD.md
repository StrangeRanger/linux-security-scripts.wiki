# Introduction

`sshd.sh` hardens the sshd-server, by modifying it's configuration file (`sshd_config`). You can see the list of settings that are modified, down below in the example output.

Example output:

```txt
We will now harden sshd. Press [Enter] to continue.
Backing up 'sshd_config'...
Setting 'LogLevel VERBOSE'...
Setting 'LoginGraceTime 30'...
Setting 'PermitRootLogin no'...
Setting 'MaxAuthTries 3M'...
Setting 'MaxSessions 2'...
Setting 'PubkeyAuthentication yes'...
Setting 'PermitEmptyPasswords no'...
UsePAM already set to 'yes'
Setting 'AllowAgentForwarding no'...
Setting 'AllowTcpForwarding no'...
Setting 'X11Forwarding no'...
PrintMotd already set to 'no'
Setting 'TCPKeepAlive no'...
Setting 'Compression no'...
Setting 'ClientAliveInterval 300'...
Setting 'ClientAliveCountMax 2'...

Restarting sshd...

Done
NOTE: It is highly recommended to manually:
1) Change the default sshd port (22)
2) Disable PasswordAuthentication in favor of PubkeyAuthentication
3) Add 'AllowUsers [your username]' to the bottom of 'sshd_config'
```

## Change Log

### v1.0.3 - 2020-12-01

#### Changed

* Changed commenting style

#### Fixed

* Added missing variable to 'echo', causing text color to stay cyan

<hr>

### v1.0.2 - N/A

#### Added

* Checks if `sshd_config` exists before attempting to modify the file

<hr>

### v1.0.1 - N/A

#### Added

* Now prompts the user before performing actions

#### Fixed

* Fixed script not wanting to run as root

<hr>

### v1.0.0

* Initial creation
