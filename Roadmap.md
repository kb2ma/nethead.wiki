## Near-term
### Network setup
Presently, we collect RSS readings, which is a good first step. However, the network is limited to two motes, and their host configuration must be entered manually in Adagios. We must support larger networks and make it easier to add motes to the network, which leads to a couple of specific tasks: [#1](https://github.com/kb2ma/nethead/issues/1) and [#2](https://github.com/kb2ma/nethead/issues/2).

## Long-term
### D3-based map
We would like to show a map of mote connectivity. Nagvis provides a PHP-based implementation, but D3 provides a variety of beautiful visualizations, including maps. John Baldwin created a Django-based [example app](https://github.com/johnbaldwin/visdjango) that includes D3 integration and [charting with NVD3](https://github.com/areski/django-nvd3). Also see John's [presentation slides](http://www.slideshare.net/jlbaldwin/visdjango-presentation-djangobostonoct2014). Perhaps the [Vincent library](https://github.com/wrobstory/vincent) is worth investigating.

### COMI standardization
Several IETF contributors are developing the [CoAP Management Interface (COMI) draft](https://datatracker.ietf.org/doc/draft-vanderstok-core-comi/) for use with LLNs. This interface includes mote management features as well as monitoring, based on existing MIBs and standards. It also provides a well-defined path for development of LLN-specific management and statistics.

