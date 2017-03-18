### Intro

This is a simple recipe to get a working cron from the cronie/anacron combination. 

See the references for all the possible alternatives.

### Install Cron Packages

```emerge cronie anacron```

Arrange to run as services/on-boot:

    rc-config add cronie
    rc-config add anacron

### Configure System Crontab

Replace these lines in /etc/crontab:

    # check scripts in cron.hourly, cron.daily, cron.weekly and cron.monthly
    # if anacron is not present
    59  *  * * *    root    [ ! -x /etc/cron.hourly/0anacron ] && rm -f /var/spool/cron/lastrun/cron.hourly
    9  3  * * *     root    [ ! -x /etc/cron.hourly/0anacron ] && rm -f /var/spool/cron/lastrun/cron.daily
    19 4  * * 6     root    [ ! -x /etc/cron.hourly/0anacron ] && rm -f /var/spool/cron/lastrun/cron.weekly
    29 5  1 * *     root    [ ! -x /etc/cron.hourly/0anacron ] && rm -f /var/spool/cron/lastrun/cron.monthly
    */10  *  * * *  root    [ ! -x /etc/cron.hourly/0anacron ] && { test -x /usr/sbin/run-crons && /usr/sbin/run-crons ; }

With this line:

    30 7 * * *      root    /usr/sbin/anacron -s

### Configure anacron

Uncomment these lines in /etc/anacrontab:

    1       5       cron.daily      run-parts /etc/cron.daily
    7       10      cron.weekly     run-parts /etc/cron.weekly
    30      15      cron.monthly    run-parts /etc/cron.monthly

### Test Run 

    /etc/init.d/anacron start

### User Setup

Non-root users need to be added to the cron group in order to create a crontab.

### Reference

1. [gentoo cron documentation](https://wiki.gentoo.org/wiki/Cron)
2. [gentoo Using anacron](https://wiki.gentoo.org/wiki/Cron#Using_anacron)