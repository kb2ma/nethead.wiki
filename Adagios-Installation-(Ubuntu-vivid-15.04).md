Posted 2015-05-30

This page documents the steps to install and run Adagios from source, on an up-to-date Ubuntu vivid (15.04) workstation. Adagios provides a user interface to a Nagios3 installation.

## Installation
This section is based on the [instructions](https://github.com/opinkerfi/adagios/wiki/Installing-Adagios-from-source-on-Debian) from the Adagios wiki.

### Prerequisites
Some packages in the instructions already were installed on my workstation.

Already installed:
* git
* python-simplejson

Added:
* apache2
* libapache2-mod-wsgi
* python-django -- Installed v1.6.6 from [Debian snapshots](http://snapshot.debian.org/package/python-django/1.6.6-1/) (in a local deb repository). Adagios does not support 1.7 yet, according to its setup.py.
* check-mk-livestatus
* nagios3 (password 'admin')
* pnp4nagios -- Installed 'pnp4nagios-web-config-nagios3' rather than the recommended 'pnp4nagios-web-config-icinga'
* libgmp-dev
* python-dev
* python-paramiko
* pynag -- Installed from source (setup.py build, install)
* nsca -- Required by nethead

### Install source and configure
Cloned git@github.com:opinkerfi/adagios.git to ~/src, then copied to /opt. Set root:root as owner.

`adagios.conf`: Followed instructions to change references from 'nagios' to 'nagios3'. Also performed the steps below.

`adagios.conf`: Updated entry 'destination_directory' to reference 'nagios3' rather than 'nagios'. Added the line below to /etc/nagios3/nagios.cfg:

cfg_dir=/etc/nagios3/adagios


`adagios.conf`: Updated entry 'nagios_binary' to reference 'nagios3' rather than 'nagios'.

`adagios.conf`: Updated entry 'pnp_filepath' to actual path:

    pnp_filepath=/usr/share/pnp4nagios/html/index.php

Ran pynag commands for mk-livestatus broker_module and use of `/etc/adagios`.

Created `/etc/apache2/conf-available/adagios.conf` and generated password entry (adagios:admin).


## Usage Notes
After restarting Adagios, see three messages::

    Folder /var/lib/adagios/userdata can't be created. Be sure Adagios has write access on its parent.
    Destination for new objects (/etc/nagios3/adagios/) is not defined in nagios.cfg.
    Configs have changed. You need to reload for changes to take effect.
    
Created the `/var/lib/adagios` directory and changed owner to nagios:nagios.

Added the line below to /etc/nagios3/nagios.cfg:

    cfg_dir=/etc/nagios3/adagios


Copied `/opt/adagios/adagios/etc/sudoers.d/adagios` to `/etc/sudoers.d`. Changed its startup command line to reference 'nagios3' rather than 'nagios' as shown below:

    nagios             ALL = (root) NOPASSWD: /etc/init.d/nagios3

With these changes, all host and service checks run as expected.

PNP4Nagios not working:

    perfdata directory "/var/lib/pnp4nagios/perfdata/" is empty. Please check your Nagios config. <a href="http://docs.pnp4nagios.org/faq/3">Read FAQ online</a>

Changed livestatus configuration in `/etc/pnp4nagios/config.php`:

    $conf['livestatus_socket'] = "unix:/var/lib/nagios3/rw/livestatus";

Changed `/etc/nagios3/nagios.cfg` to process performance data, per Debian README for pnp4nagios::

    process_performance_data = 1
    broker_module=/usr/lib/pnp4nagios/npcdmod.o config_file=/etc/pnp4nagios/npcd.cfg

Changed /etc/default/npcd` so 'RUN="yes"'. Also updated `/etc/nagios3/nagios.cfg` to check for the external commands sent by nethead::

    check_external_commands=1

### Installing and Running okconfig
Before installation, modified several files to reference 'nagios3' rather than 'nagios'.

**Notes:**

Did not modify `./usr/share/okconfig/pnp4nagios.cfg`. Not sure if `/var/spool/nagios...` should change to use 'nagios3'

Did not modify `./etc/nagios/cgi.cfg`, `./etc/nagios/nagios.cfg`, or ./`etc/httpd/conf.d/nagios.conf`. I already have these files installed, and they are OK. Just saving time -- the files may need to be changed for a different installation.

In general, did not change `/usr/lib/nagios` for plugins. It looks like the monitoring-plugins packages still use this directory.

Stopped at `./etc/okconfig.conf`. Rerun the command below, change other references to 'nagios', and reinstall:

    find . -type f -exec grep -H "nagios" {} \; |less

### Issues adding a host
Tried to add a new host via the Adagios web UI. Ran into several issues:
* Adagios attempted to create an `/etc/nagios3/.git` repository, but git failed with 'empty ident name not allowed'.
* Permission failures also occured, so changed owner of `/etc/nagios3` tree to 'nagios:root'.

So set up git repository as shown below:

    root@verix:/etc/nagios3# git init
    root@verix:/etc/nagios3# git config user.email "nagios@verix"
    root@verix:/etc/nagios3# git config user.name "nagios"

### Issues adding a service
Must define a check command, so used "return-ok".

## Staying up to Date
* Stop Apache
* Update pynag source, and install via setup.py
* Update Adagios source, and copy to /opt/adagios.
* Start Apache