# VSCP over UDP

UDP be used to send and receive VSCP frames, non encrypted or encrypted and with or with out a frame acknowledge.

**Default Port:** 33333

### The packet format

See [VSCP general binary protocol](https://grodansparadis.github.io/vscp-doc-spec/#/./vscp_over_binary) for the general binary protocol. The UDP protocol is a subset of the general binary protocol

### Client libraries

* Python: [pyvscpudp](https://grodansparadis.github.io/pyvscpudp/) (`pip install pyvscpudp`) sends and receives events in this format, plain, AES encrypted or HMAC authenticated.

[filename](./bottom_copyright.md ':include')
 
