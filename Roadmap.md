## Near-term
### D3-based map
We would like to show a graph-like map of mote connectivity, with nodes and links. D3's data-driven approach is well suited to this goal, and it provides for a variety of beautiful visualizations. We have forked the the [directed-graph-creator](https://github.com/cjrd/directed-graph-creator) library as [Linger](https://github.com/kb2ma/linger). Presently, development is taking place in [a copy](https://github.com/kb2ma/adagios/blob/nethead/adagios/media/external/linger/js/linger.js) within our Adagios fork. This work is similar to the experimental map already in Adagios, so integration has been straightforward.

## Long-term
### Network setup
Presently, Nethead's RSS reporting provide a minimally useful system, but each mote is limited to two or three neighbors. We plan to increase payload efficiency to support more neighbors per mote. See the [Issues page](https://github.com/kb2ma/nethead/issues), #3, about use of the MessagePack format. Beyond the payload format, we can provide a more scalable solution with support for the CoAP block protocol.

### COMI standardization
Several IETF contributors are developing the [CoAP Management Interface (COMI) draft](https://datatracker.ietf.org/doc/draft-vanderstok-core-comi/) for use with LLNs. This interface includes mote management features as well as monitoring, based on existing MIBs and standards. It also provides a well-defined path for development of LLN-specific management and statistics.

