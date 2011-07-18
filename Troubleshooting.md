Index:

* No job gets executed on Ubuntu with RVM

## Troubleshooting Details

### No job gets executed on Ubuntu with RVM
The typical setting for ~/.bashrc on Ubuntu disable everything when the shell is not interactive.
You should find the following two lines inside ~/.bashrc of your user:

    # If not running interactively, don't do anything
    [  -z "$PS1" ] && return

The only fix is to comment them out.