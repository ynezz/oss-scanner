# odhcpd threat model

odhcpd provides DHCPv4, DHCPv6, router advertisement and neighbor discovery
services on routers. Peers on a served link can supply DHCP and ICMPv6 messages.
Relay deployments also exchange messages across configured links. Treat network
inputs as untrusted at the boundary with the router's networking service.

The draft covers the DHCP server and relay paths, router discovery and neighbor
discovery, and their interactions with leases and router state. UCI
configuration and ubus are local interfaces whose reach depends on the router's
configuration and access controls. The full build with ubus and DHCPv4
support is at `/src/build/odhcpd`.
