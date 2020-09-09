# Root Locker

`root-locker.sh` locks and removes the root account's password (if one is set). This prevents any user from being able to log into the account.

Example output:

```txt
We will now disable the root account. Press [Enter] to continue.
Backing up original 'shadow'...
Disabling root account...
passwd: password expiry information changed.

The root account has been locked
```

## Change Log

<hr>

### v1.0.2

Fixes

* Fixed placement of `read -p "We will now disable the root account. Press [Enter] to continue."`

Other

* N/A

<hr>

### v1.0.0

* Initial creation
