Nethead implements CoAP-based monitoring for a low-power/lossy network (LLN), and uses the [Adagios](http://adagios.org)/[Nagios](http://www.nagios.org) family of network monitoring tools for reporting and storage. The graphic below shows the elements of the system, and below that is a more detailed explanation. 

![](https://github.com/kb2ma/nethead/wiki/images/nethead-overview.png)

## Motes, Border Router, and Nethead Server
Presently, the mote-level elements are built on [OpenWSN](http://openwsn.org) firmware and software.
* Mote firmware: [nethead branch](https://github.com/kb2ma/openwsn-fw/tree/nethead) of kb2ma clone of openwsn-fw repository.