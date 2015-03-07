## Near-term
### Network setup
Presently, Nethead's RSS reporting provide a minimally useful system, but each mote is limited to two or three neighbors. We plan to increase payload efficiency to support more neighbors per mote. See the [Issues page](https://github.com/kb2ma/nethead/issues), #3, about use of the MessagePack format. Beyond the payload format, we can provide a more scalable solution with support for the CoAP block protocol.

## Long-term
### D3-based map
We would like to show a map of mote connectivity. Nagvis provides a PHP-based implementation for Nagios, but D3 provides a variety of beautiful visualizations, including maps. John Baldwin created a Django-based [example app](https://github.com/johnbaldwin/visdjango) that includes D3 integration and [charting with NVD3](https://github.com/areski/django-nvd3). Also see John's [presentation slides](http://www.slideshare.net/jlbaldwin/visdjango-presentation-djangobostonoct2014). Perhaps the [Vincent library](https://github.com/wrobstory/vincent) is worth investigating.

### COMI standardization
Several IETF contributors are developing the [CoAP Management Interface (COMI) draft](https://datatracker.ietf.org/doc/draft-vanderstok-core-comi/) for use with LLNs. This interface includes mote management features as well as monitoring, based on existing MIBs and standards. It also provides a well-defined path for development of LLN-specific management and statistics.

