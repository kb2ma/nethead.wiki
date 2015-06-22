Nethead implements CoAP-based monitoring for a low-power/lossy network (LLN), and uses the [Adagios](http://adagios.org)/[Nagios](http://www.nagios.org) family of network monitoring tools for reporting and storage. Below is a screenshot of Adagios with a map of a three-node network, showing link-layer connectivity and RSS values.

![](https://github.com/kb2ma/nethead/wiki/files/llnmap.png)

Below is a graphic of the elements of the system, followed by a brief feature description and links to implementations. 

![](https://github.com/kb2ma/nethead/wiki/files/nethead-overview.png)

Nethead includes three components. The Agent resides on the motes and border router, and collects and forwards monitored state to the Manager via CoAP messages. The Manager translates the Agent data into NSCA messages to the Adagios/Nagios server. The Adagios UI then presents the motes and border router as hosts, and monitored state as services.

## Features
Presently, the Agent reports RSS readings once per minute, starting at bootup. Nethead Manager accepts the readings, and automatically creates the Nagios host and service records ([screenshot](https://github.com/kb2ma/nethead/wiki/files/host-service-list.png)). Adagios provides a nice graph of the RSS readings ([screenshot](https://github.com/kb2ma/nethead/wiki/files/rss-service-graph.png)) as well as [the map](https://github.com/kb2ma/nethead/wiki/Using-Nethead) shown above. Presently the size of the message payload limits the number of neighbors per mote to two or three.

See the [Roadmap page](https://github.com/kb2ma/nethead/wiki/Roadmap) for next steps and development goals.

## Motes and Border Router
Presently, the mote-level Agent elements are built on the [OpenWSN](http://openwsn.org) project.

### Motes
Firmware is provided by the [nethead branch](https://github.com/kb2ma/openwsn-fw/tree/nethead) of openwsn-fw repository clone. The Agent is activated when the mote boots (`apps=cnethead` when build). We use [OpenMote](http://openmote.com) hardware.

### Border Router
Software is provided by the [nethead branch](https://github.com/kb2ma/openwsn-sw/tree/nethead) of openwsn-sw repository clone, in the OpenVisualizer application. OpenVisualizer is an interactive development and debugging tool, implemented in Python, that includes router functionality. The Agent is implemented as a package within OpenVisualizer, and is activated when the DAGroot mote is selected. The Agent uses the [SOS CoAP library](https://github.com/kb2ma/soscoap).

We routinely use a BeagleBone to host OpenVisualizer. See the [setup instructions](https://github.com/kb2ma/nethead/wiki/BeagleBone-OpenVisualizer-Border-Router).

## Monitoring/Management Web Server

### Nethead Manager
Software is provided in the [master branch](https://github.com/kb2ma/nethead/tree/master) of the project that hosts this wiki. The Manager is a standalone Python application, and we run it from the command line. It uses the [pynag library](https://github.com/kb2ma/nethead/wiki/Pynag-Installation) to format and send NSCA messages to Nagios, as well as the [SOS CoAP library](https://github.com/kb2ma/soscoap).

### Adagios, etc.
Software is provided by a [nethead branch](https://github.com/kb2ma/adagios/tree/nethead) of the Adagios source. We captured the [details of installation](https://github.com/kb2ma/nethead/wiki/Adagios-Installation). The LLN Map in the graphic above is based on the D3 library. The [source](https://github.com/kb2ma/adagios/tree/nethead/adagios/media/external/linger) is a fork of [directed-graph-creator](https://github.com/cjrd/directed-graph-creator), adapted to display network state.

We install Nagios 3 from the [Debian package](https://packages.debian.org/jessie/nagios3). We also use the [Django 1.6 package](http://snapshot.debian.org/package/python-django/1.6.6-1/) from the Debian Snapshots repository, since Adagios was not compatible with 1.7 at the time of installation.
