# Introduction

`root-locker.sh` locks and removes the root account's password (if one is set). This prevents users from being able to log into root via `su`. Note that it doesn't not prevent users from becoming root via methods such as `sudo su`.

Example output:

```txt
We will now disable the root account. Press [Enter] to continue.
Backing up original 'shadow'...
Disabling root account...
passwd: password expiry information changed.

The root account has been locked
```

## Change Log

### v1.0.3 - 2020-12-01

#### Changed

* Changed commenting style

#### Fixed

* Added missing variable to 'echo', causing text color to stay cyan

<hr>

### v1.0.2 - N/A

#### Changed

* Changed placement of `read -p "We will now disable the root account. Press [Enter] to continue."`

<hr>

### v1.0.0 - N/A

* Initial creation
