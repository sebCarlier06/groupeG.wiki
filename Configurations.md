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

hostname SW-02

vlan 10
 name MGM
!
vlan 20
 name SERVER
!
vlan 30
 name PROD
!
vlan 40
 name WIRELESS
!
vlan 45
 name PC01
!
vlan 46
 name PC02
!
vlan 89
 name 89
!
vlan 91
 name XXX
!
vlan 92
 name COMPTA
!
vlan 99
 name NATIVE

interface FastEthernet0/1
 switchport mode trunk
!
interface FastEthernet0/2
!
interface FastEthernet0/3
 switchport access vlan 30
 switchport mode access
!
interface FastEthernet0/4
 switchport access vlan 30
 switchport mode access
!
interface FastEthernet0/5
 switchport access vlan 30
 switchport mode access
!
interface FastEthernet0/6
 switchport access vlan 30
 switchport mode access
!
interface FastEthernet0/7
 switchport access vlan 30
 switchport mode access
!
interface FastEthernet0/8
 switchport access vlan 30
 switchport mode access
!
interface FastEthernet0/9
 switchport access vlan 30
 switchport mode access
!
interface FastEthernet0/10
 switchport access vlan 30
 switchport mode access


## Switch layer 3

hostname SW-03

interface FastEthernet0/1
 switchport mode trunk
!
interface FastEthernet0/2
!
interface FastEthernet0/3
 switchport access vlan 20
 switchport mode access
!
interface FastEthernet0/4
 switchport access vlan 20
 switchport mode access
!
interface FastEthernet0/5
 switchport access vlan 20
 switchport mode access
!
interface FastEthernet0/6
 switchport access vlan 20
 switchport mode access
!
interface FastEthernet0/7
 switchport access vlan 20
 switchport mode access
!
interface FastEthernet0/8
 switchport access vlan 20
 switchport mode access
!
interface FastEthernet0/9
 switchport access vlan 20
 switchport mode access
!
interface FastEthernet0/10
 switchport access vlan 20
 switchport mode access



## CSW-01

interface GigabitEthernet1/0/1
 no switchport
 ip address 10.0.1.1 255.255.255.0
!
interface GigabitEthernet1/0/3
 switchport access vlan 40
 switchport mode access
!
interface GigabitEthernet1/0/5
 switchport access vlan 20
 switchport mode access
!

interface GigabitEthernet1/0/7
 switchport trunk encapsulation dot1q
 switchport mode trunk
!

interface GigabitEthernet1/0/9
 switchport trunk encapsulation dot1q
 switchport mode trunk
!
interface GigabitEthernet1/0/10
!
interface GigabitEthernet1/0/11
 description vers server
 switchport access vlan 20
 switchport mode access
!
interface Vlan10
 ip address 10.0.10.1 255.255.255.0
!
interface Vlan20
 ip address 10.0.20.1 255.255.255.0
!
interface Vlan30
 ip address 10.0.30.1 255.255.255.0
!
interface Vlan40
 ip address 10.0.40.1 255.255.255.0
!
router rip
 network 10.0.0.0
!
ip classless
ip route 0.0.0.0 0.0.0.0 10.0.1.254
ip http server


## Serveurs