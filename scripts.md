The scripts section lists python files, which should be executed on startup.
They are not necessarily meant to do anything on startup, but rather define functions which are used by endpoints and macros, and to set initial values for more complicated routines.
Paths are relative to the location of `heinz.conf` (`/etc/heinz` per default).

# Example

    scripts
    {
        "scripts/main.py"
    }