# Introduction

`sshd.sh` hardens the sshd-server, by modifying it's configuration file (`sshd_config`). You can see the list of settings that are modified, down below in the example output.

Example output:

```txt
We will now harden sshd. Press [Enter] to continue.
Backing up 'sshd_config'...
Setting 'LogLevel VERBOSE'...
Setting 'LoginGraceTime 30'...
Setting 'PermitRootLogin no'...
Setting 'MaxAuthTries 3'...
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

Finished hardening sshd
It is highly recommended to manually:
1) Change the default sshd port (22)
2) Disable PasswordAuthentication in favor of PubkeyAuthentication
3) Add 'AllowUsers [your username]' to the bottom of 'sshd_config'
```

## Change Log

### v1.1.1 - 2022-07-13

#### Changed

- Changed how the variables used to change the color of output text, are formatted, in the hopes of increasing portability.
- Exit codes beyond 1, were reverted back to 1.
- Other efficiency changes.

### v1.1.0 - 2022-07-10

#### Added

- Sets `KbdInteractiveAuthentication` to `KbdInteractiveAuthentication no`.
  - This setting is introduced in Ubuntu 22.04, seeming to replace `ChallengeResponseAuthentication`.
- Asks if the end user would like to overwrite the existing backup of `sshd_config`, if it exists.

#### Changed

- Modified exit codes.
- Modified the output text, depending on whether the specific configurations have already been set.
- Updated the flags and regex used by `sed` to set the configurations.

### v1.0.3 - 2020-12-01

#### Changed

- Changed commenting style.

#### Fixed

- Added missing variable to `echo`, resulting in the text color to remain cyan.

### v1.0.2 - N/A

#### Added

- Checks if `sshd_config` exists before attempting to modify the file.

### v1.0.1 - N/A

#### Added

- Now prompts the user before performing actions.

#### Fixed

- Fixed script not wanting to run as root.

### v1.0.0

- Initial creation.
