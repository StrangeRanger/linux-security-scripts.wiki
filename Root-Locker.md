# Introduction

`root-locker.sh` locks and removes the root account's password (if one is set). This prevents users from successfully logging into the root account via `su`. Note that it doesn't not prevent users from becoming root via methods such as `sudo su`.

Example output:

```txt
We will now disable the root account. Press [Enter] to continue.
Disabling root account...
passwd: password expiry information changed.

The root account has been locked
```

## Change Log

### v1.0.5 - 2022-07-13

#### Changed

- Changed how the variables used to change the color of output text, are formatted, in the hopes of increasing portability.
- Exit codes beyond 1, were reverted back to 1.

### v1.0.4 - 2022-07-10

#### Changed

- Modified exit codes.
- No longer backs up `/etc/shadow`.

### v1.0.3 - 2020-12-01

#### Changed

- Changed commenting style.

#### Fixed

- Added missing variable to `echo`, resulting in the text color to remain cyan.

### v1.0.2 - N/A

#### Changed

- Changed placement of `read -p "We will now disable the root account. Press [Enter] to continue."`.

### v1.0.0 - N/A

- Initial creation.
