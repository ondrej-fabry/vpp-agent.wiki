# VPP commands for VRF

## Create new iface

`create packet-generator interface pg0`

## Add/Del IP addr to iface

`set int ip address pg0 9.0.1.102/24`

`set int ip address del pg0 all`

# Add/Del VRF table

`ip table add 10`

`ip table del 10`

## Assign VRF table to iface

`set int ip table pg0 10`

## Add/Del IP route in VRF table

`ip route add 112.1.1.3/32 table 1 via 8.42.0.1`

`ip route del 112.1.1.3/32 table 1 via 8.42.0.1`

## Show VRF tables

`show ip fib`

`show ip fib table 10`

# Add/Del ARP entry

`set ip arp pg0 9.0.1.111 00:01:02:03:04:05`

`set ip arp pg0 9.0.1.101 00:01:02:03:04:06 static`

`set ip arp del pg0 9.0.1.111 00:01:02:03:04:05`

# Add ARP proxy

`set ip arp pg0 9.0.1.111 00:01:02:03:04:05 proxy 10.3.3.1 - 10.3.3.10`

`set ip arp pg0 9.0.1.111 00:01:02:03:04:05 proxy 10.3.3.1 - 10.3.3.10`
