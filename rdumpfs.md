## Backup to Synology DSM 6

By default the admin account is disabled - it needs to be enabled for rysnc-over-ssh as root - otherwise these errors will be reported at the client:

    ERROR: user has disabled/expired
    rsync error: wrong password (code 44) at main.c(1090) [Receiver=3.0.9]
    rsync: connection unexpectedly closed (112 bytes received so far) [sender]
    rsync error: unexplained error (code 44) at io.c(226) [sender=3.1.2]

And of course it appears that you can't rename the admin account...

## Changing Password

The synology busybox binary is built without the `passwd` applet.

So to change the root passwd from an ssh/sudo session: `synouser --setpw root <newpasswd>`

## References

[Securing DSM](http://www.wijngaard.org/securing-the-dsm-desktop-when-accessed-from-the-internet/)
