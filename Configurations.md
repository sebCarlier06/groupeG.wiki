# Configurations

## Routeur

Router#sh run

hostname Router

interface FastEthernet0/0

 ip address 10.100.0.7 255.255.255.0

 ip nat outside

 no ip virtual-reassembly in

 duplex auto

 speed auto

interface FastEthernet0/1

 ip address 10.0.1.254 255.255.255.0

 ip nat inside

 no ip virtual-reassembly in

 duplex auto

 speed auto

router rip

 network 10.0.0.0

ip forward-protocol nd

no ip http server

no ip http secure-server

ip nat inside source list 1 interface FastEthernet0/0 overload

ip route 0.0.0.0 0.0.0.0 10.100.0.254

access-list 1 permit 10.0.1.0 0.0.0.255

access-list 1 permit 10.0.20.0 0.0.0.255

## Switchs layer 2

## Switch layer 3

## Serveurs