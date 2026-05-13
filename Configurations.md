# Configurations

## Routeur

Le routeur sert à relier le réseau à l’extérieur et à la connexion Internet. Il utilise NAT pour permettre à plusieurs réseaux internes de partager une seule adresse publique. Il utilise RIP pour le routage

```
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
```

## SW-02

Le switch permet la division du réseau en plusieurs vlans pour séparer les différentes types de trafic (production, serveurs...)

```
hostname SW-02

vlan 10
 name MGM

vlan 20
 name SERVER

vlan 30
 name PROD

vlan 40
 name WIRELESS

vlan 45
 name PC01

vlan 46
 name PC02

vlan 89
 name 89

vlan 91
 name XXX

vlan 92
 name COMPTA

vlan 99
 name NATIVE

interface FastEthernet0/1
 switchport mode trunk

interface FastEthernet0/2

interface FastEthernet0/3
 switchport access vlan 30
 switchport mode access

interface FastEthernet0/4
 switchport access vlan 30
 switchport mode access

interface FastEthernet0/5
 switchport access vlan 30
 switchport mode access

interface FastEthernet0/6
 switchport access vlan 30
 switchport mode access

interface FastEthernet0/7
 switchport access vlan 30
 switchport mode access

interface FastEthernet0/8
 switchport access vlan 30
 switchport mode access

interface FastEthernet0/9
 switchport access vlan 30
 switchport mode access

interface FastEthernet0/10
 switchport access vlan 30
 switchport mode access
```

## SW-03

Le switch SW-03 a le même rôle que le switch SW-02

```
hostname SW-03

interface FastEthernet0/1
 switchport mode trunk

interface FastEthernet0/2

interface FastEthernet0/3
 switchport access vlan 20
 switchport mode access

interface FastEthernet0/4
 switchport access vlan 20
 switchport mode access

interface FastEthernet0/5
 switchport access vlan 20
 switchport mode access

interface FastEthernet0/6
 switchport access vlan 20
 switchport mode access

interface FastEthernet0/7
 switchport access vlan 20
 switchport mode access

interface FastEthernet0/8
 switchport access vlan 20
 switchport mode access

interface FastEthernet0/9
 switchport access vlan 20
 switchport mode access

interface FastEthernet0/10
 switchport access vlan 20
 switchport mode access
```

## CSW-01

Le switch CSW-01 sert au routage inter-vlan. Il a des interfaces VLAN qui permettent la communication entre les différents réseaux internes (VLAN 10, 20, 30 et 40). Il est également directement connecté au routeur et participe au routage via RIP

```
interface GigabitEthernet1/0/1
 no switchport
 ip address 10.0.1.1 255.255.255.0

interface GigabitEthernet1/0/3
 switchport access vlan 40
 switchport mode access

interface GigabitEthernet1/0/5
 switchport access vlan 20
 switchport mode access

interface GigabitEthernet1/0/7
 switchport trunk encapsulation dot1q
 switchport mode trunk

interface GigabitEthernet1/0/9
 switchport trunk encapsulation dot1q
 switchport mode trunk

interface GigabitEthernet1/0/10

interface GigabitEthernet1/0/11
 description vers server
 switchport access vlan 20
 switchport mode access

interface Vlan10
 ip address 10.0.10.1 255.255.255.0

interface Vlan20
 ip address 10.0.20.1 255.255.255.0

interface Vlan30
 ip address 10.0.30.1 255.255.255.0

interface Vlan40
 ip address 10.0.40.1 255.255.255.0

router rip
 network 10.0.0.0

ip classless
ip route 0.0.0.0 0.0.0.0 10.0.1.254
ip http server
```


CSW-01 LATEST

CSW-01#SH RUN
Building configuration...

Current configuration : 2703 bytes
!
version 12.2
no service pad
service timestamps debug uptime
service timestamps log uptime
no service password-encryption
!
hostname CSW-01
!
!
username admin privilege 15 secret 5 $1$3/ak$Qo943NsBTYMTMzGhFWXRo.
no aaa new-model
switch 1 provision ws-c3750g-24ts-1u
system mtu routing 1500
ip subnet-zero
ip routing
ip domain-name lab.local
!
!
!
!
no file verify auto
spanning-tree mode pvst
spanning-tree extend system-id
!
vlan internal allocation policy ascending
!
interface GigabitEthernet1/0/1
 no switchport
 ip address 10.0.1.1 255.255.255.0
!
interface GigabitEthernet1/0/2
!
interface GigabitEthernet1/0/3
 switchport access vlan 40
 switchport mode access
!
interface GigabitEthernet1/0/4
!
interface GigabitEthernet1/0/5
 switchport access vlan 60
 switchport mode access
!
interface GigabitEthernet1/0/6
!
interface GigabitEthernet1/0/7
 switchport trunk encapsulation dot1q
 switchport mode trunk
 ip dhcp snooping trust
!
interface GigabitEthernet1/0/8
!
interface GigabitEthernet1/0/9
 switchport access vlan 20
 switchport trunk encapsulation dot1q
 switchport mode access
!
interface GigabitEthernet1/0/10
!
interface GigabitEthernet1/0/11
 description vers server
 switchport access vlan 20
 switchport mode access
!
interface GigabitEthernet1/0/12
 switchport access vlan 40
 switchport mode access
!
interface GigabitEthernet1/0/13
 switchport access vlan 20
 switchport mode access
!
interface GigabitEthernet1/0/14
!
interface GigabitEthernet1/0/15
!
interface GigabitEthernet1/0/16
!
interface GigabitEthernet1/0/17
 switchport access vlan 30
 switchport mode access
!
interface GigabitEthernet1/0/18
!
interface GigabitEthernet1/0/19
!
interface GigabitEthernet1/0/20
!
interface GigabitEthernet1/0/21
!
interface GigabitEthernet1/0/22
!
interface GigabitEthernet1/0/23
!
interface GigabitEthernet1/0/24
!
interface GigabitEthernet1/0/25
!
interface GigabitEthernet1/0/26
!
interface GigabitEthernet1/0/27
!
interface GigabitEthernet1/0/28
!
interface Vlan1
 no ip address
 shutdown
!
interface Vlan10
 ip address 10.0.10.1 255.255.255.0
!
interface Vlan20
 ip address 10.0.20.1 255.255.255.0
!
interface Vlan30
 ip address 10.0.30.1 255.255.255.0
 ip helper-address 10.0.20.11
!
interface Vlan40
 ip address 10.0.40.1 255.255.255.0
!
interface Vlan60
 ip address 10.0.60.1 255.255.255.0
!
router rip
 network 10.0.0.0
 no auto-summary
!
ip classless
ip route 0.0.0.0 0.0.0.0 10.0.1.254
ip http server
!
access-list 1 permit 10.0.60.0 0.0.0.255
!
control-plane
!
!
line con 0
line vty 0 4
 access-class MGM-Telent in
 exec-timeout 5 0
 login local
 transport input telnet
line vty 5 15
 access-class MGM-Telent in
 exec-timeout 5 0
 login local
 transport input telnet
!
end

