Nethead implements CoAP-based monitoring for a low-power/lossy network (LLN), and uses the [Adagios](http://adagios.org)/[Nagios](http://www.nagios.org) family of network monitoring tools for reporting and storage. Below is a graphic of the elements of the system, followed by a brief feature description and links to implementations. 

![](https://github.com/kb2ma/nethead/wiki/files/nethead-overview.png)

## Features
Presently, the system retrieves RSS readings from the motes and presents them on the monitoring server. Supports only two motes: the border router and a leaf node. The user must manually define the host and service in Adagios. See a [screenshot](http://cytheric.net/files/rss-adagios-pynag.png).

## Motes and Border Router
Presently, the mote-level Collector elements are built on the [OpenWSN](http://openwsn.org) project.

### Motes
Firmware is provided by the [nethead branch](https://github.com/kb2ma/openwsn-fw/tree/nethead) of openwsn-fw repository clone. The Collector is activated when the mote boots. We use [OpenMote](http://openmote.com) hardware.

### Border Router
Software is provided by the [nethead branch](https://github.com/kb2ma/openwsn-sw/tree/nethead) of openwsn-sw repository clone. The Collector is implemented as a package within the OpenVisualizer application. OpenVisualizer is an interactive development and debugging tool, implemented in Python, that includes router functionality. At any rate, we routinely use a BeagleBone to host OpenVisualizer. See the [setup instructions](http://cytheric.net/ref/beaglebone.html).

## Monitoring/Management Web Server

### Nethead Manager
Software is provided in the [master branch](https://github.com/kb2ma/nethead/tree/master) of the project that hosts this wiki. The Manager is a standalone Python application that listens for messages from the Collector motes, and pushes NSCA service checks to the Nagios server via the [pynag library](https://github.com/pynag/pynag).


