Nethead implements CoAP-based monitoring for a low-power/lossy network (LLN), and uses the [Adagios](http://adagios.org)/[Nagios](http://www.nagios.org) family of network monitoring tools for reporting and storage. Below is a graphic of the elements of the system, followed by a brief feature description and links to implementations. 

![](https://github.com/kb2ma/nethead/wiki/images/nethead-overview.png)

## Features
Presently, the system retrieves RSS readings from the motes and presents them on the monitoring server. See a [screenshot](http://cytheric.net/files/rss-adagios-pynag.png).

## Motes and Border Router
Presently, the mote-level elements are built on the [OpenWSN](http://openwsn.org) project.

### Motes
Firmware is provided by the [nethead branch](https://github.com/kb2ma/openwsn-fw/tree/nethead) of openwsn-fw repository clone. We use [OpenMote](http://openmote.com) hardware.

### Border Router
Software is provided by the [nethead branch](https://github.com/kb2ma/openwsn-sw/tree/nethead) of openwsn-sw repository clone. OpenVisualizer software performs routing functions, but it is implemented in Python as an interactive development and debugging tool. At any rate, we routinely use a BeagleBone to host OpenVisualizer. See the [setup instructions](http://cytheric.net/ref/beaglebone.html) if you're interested.

## Monitoring/Management Web Server

