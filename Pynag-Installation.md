Posted 2015-02-25

[pynag](https://github.com/pynag/pynag) works with Adagios to submit Nagios checks via the nsca package. See the [Adagios Installation](https://github.com/kb2ma/nethead/wiki/Adagios-Installation) page for background.

Installed 'nsca' and 'nsca-client' packages.

Followed instructions in nagios3 `Debian.README` to run external commands:

* Set 'check_external_commands=1' in `nagios.cfg`

Execute these commands to setup and maintain proper permissions::

    /etc/init.d/nagios3 stop
    dpkg-statoverride --update --add nagios www-data 2710 /var/lib/nagios3/rw
    dpkg-statoverride --update --add nagios nagios 751 /var/lib/nagios3
    /etc/init.d/nagios3 start
