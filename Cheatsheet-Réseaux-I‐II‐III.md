# Routeur (IPv4)

```
enable
!
configure terminal
!
hostname xxxx
!
ip domain-name xxxx
!
line console 0
 password xxxx
 login
!
service password-encryption
!
ip ssh version 2
!
line vty 0 4
 login local
 transport input ssh
 access-class xx in/out
!
crypto key generate rsa 
 1024
!
interface xxxx
 description xxxx
 ip address dhcp
 no shutdown
!
interface xxxx
 description xxxx
 ip address xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx
 no shutdown
 ip nat inside
!
interface xxxx
 description xxxx
 ip address xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx
 no shutdown
 ip nat outside
!
interface xxxx0/1
 no ip address
 no shutdown
!
interface xxxx0/1.1
 encapsulation dot1Q 1
 ip address xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx
 ip helper-address xxx.xxx.xxx.xxx
!
ip access-list standard xx
 deny xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx/any
 permit xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx/any
!
ip nat inside source list xx interface xxxx overload
!
access-list 1 permit xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx
!
ip route xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx xxxx [x]
ip route xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx [x]
!
ip route 0.0.0.0 0.0.0.0 xxxx [x]
ip route 0.0.0.0 0.0.0.0 xxx.xxx.xxx.xxx [x]
!
end
!
copy running-config startup-config
```

# Routeur (IPv6)

```
enable
!
configure terminal
!
hostname xxxx
!
ipv6 unicast-routing
!
interface xxxx
 ipv6 enable
 ipv6 address ISP-PREFIX ::xxx:x:x:x:x/xx
 no shutdown
!
interface xxxx
 ipv6 enable
 ipv6 dhcp client pd ISP-PREFIX
 ipv6 address autoconfig
 no shutdown
!
interface xxxx
 ipv6 enable
 ipv6 address xxx:xxx:xxx:xxx::x/xx
 ipv6 address FExx::x link-local
 no shutdown
!
ipv6 route xxx:xxx:x:x::/xx xxxx [x]
ipv6 route xxx:xxx:x:x::/xx xxx:xxx:x:xxx::x [x]
!
ipv6 route ::/0 xxxx [x]
ipv6 route ::/0 xxx:xxx:x:xxx::x [x]
!
end
!
copy running-config startup-config
```

# Switch

```
enable
!
configure terminal
!
hostname xxxx
!
username xxxx secret xxxx
!
ip domain-name xxxx
!
line console 0
 password xxxx
 login
!
service password-encryption
!
ip ssh version 2
!
line vty 0 15
 login local
 transport input ssh
 access-class xx in/out
!
crypto key generate rsa
 1024 
!
vlan xx
 name xxxx
!
interface xxxx
 switchport mode access
 switchport access vlan xx
 switchport port-security 
 switchport port-security mac-address sticky 
!
interface xxxx
 switchport mode trunk
!
interface vlan xx
 ip address xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx
!
ip default-gateway xxx.xxx.xxx.xxx
!
ip access-list standard xx
 deny xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx/any
 permit xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx/any
!
end
!
copy running-config startup-config
```

# Switch L3

```
enable
!
configure terminal
!
hostname xxxx
!
ip routing
!
username xxxx secret xxxx
!
ip domain-name xxxx
!
line console 0
 password xxxx
 login
!
service password-encryption
!
ip ssh version 2
!
line vty 0 4
 login local
 transport input ssh
 access-class xx in/out
!
crypto key generate rsa
 1024 
!
vlan xx
 name xxxx
!
interface xxxx
no switchport
 ip address xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx
!
interface xxxx
 switchport mode trunk
 switchport trunk allowed vlan xx,xx
!
interface vlan xx
 ip address xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx
 ip helper-address xxx.xxx.xxx.xxx
!
ip access-list standard xx
 deny xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx/any
 permit xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx/any
!
ip nat inside source list xx interface xxxx overload
!
access-list 1 permit xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx
!
end
!
copy running-config startup-config
```

# RIP (IPv4)

```
router rip
 version 2
 network xxx.xxx.xxx.xxx
 passive-interface vlan xx
 passive-interface xxxx
 default-information originate
```

# RIP (IPv6)

```
ipv6 router rip MY_RIP
 passive-interface xxxx
!
interface xxxx
 ipv6 rip MY_RIP enable
```

# OSPF (IPv4)

```
router ospf 1
 auto-cost reference-bandwidth 1000
 network xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx area 0 (masque inversé)
 passive-interface xxxx
 passive-interface vlan xx
 default-information originate
```

# OSPF (IPv6)

```
ipv6 router ospf 1
 router-id 1.1.1.1
!
interface xxxx
 ipv6 ospf 1 area 0
```

# EIGRP (IPv4)

```
router eigrp 1
 network xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx (masque inversé)
 passive-interface xxxx
 redistribute static
 no auto-summary
```

# EIGRP (IPv6)

```
ipv6 router eigrp 1
 eigrp router-id 1.1.1.1
 redistribute static
 no shutdown
!
interface xxxx
 ipv6 eigrp 1
!
```

# DHCP (IPv4)

```
ip dhcp excluded-address xxx.xxx.xxx.xxx
!
ip dhcp pool DHCP_POOL
 network xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx
 default-router xxx.xxx.xxx.xxx
 domain-name xxxx
 dns-server xxx.xxx.xxx.xxx
```

# SLAAC

```
interface xxxx
 ipv6 enable
 ipv6 address autoconfig
 no shutdown
```

# DHCP Stateless (IPv6)

```
ipv6 dhcp pool POOL_DHCP
 dns-server xxx:xxx:xxx:x::x
 domain-name xxxx
!
interface xxxx
 ipv6 enable
 ipv6 address autoconfig
 ipv6 dhcp server DHCP_POOL
 ipv6 nd other-config-flag
 no shutdown
```

# DHCP Statefull (IPv6)

```
ipv6 local pool ISP-POOL xxx:xxx:xxx::/xx xx
!
ipv6 dhcp pool POOL_DHCP
 dns-server xxx:xxx:xxx:x::x
 domain-name xxxx
 address prefix xxx:xxx:xxx:x::/xx
 prefix-delegation pool ISP-POOL
!
interface xxxx
 ipv6 enable
 ipv6 dhcp server DHCP_POOL
 ipv6 nd managed-config-flag
 no shutdown
```

# Native VLAN (Switch)

```
interface xxxx
 switchport trunk native vlan xx
 switchport mode trunk
```

# Native VLAN (Switch L3)

```
interface xxxx
 switchport trunk native vlan xx
 switchport trunk encapsulation dot1q
 switchport mode trunk
```

# STP (Switch)

```
spanning-tree vlan xx root primary
```

# IPv6 Tunnel

```
interface xxxx
 ipv6 enable
 ipv6 address xxx:xxx:x::x/xx
 no shutdown
!
interface xxxx
 ip address xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx
 no shutdown
!
interface tun0
 ipv6 enable
 tunnel mode ipv6ip [isatap]
 tunnel source xxxx
 tunnel destination xxx.xxx.xxx.xxx
 ipv6 address xxx::x/xx
 ipv6 ospf 1 area 0
!
ipv6 route xxx:xxx:x::/xx xxx::x
```

# HSRP

```
*** RT-01 ***

interface xxxx
 ip address xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx
 standby version 2
 standby 1 ip xxx.xxx.xxx.xxx
 standby 1 priority 105
 standby 1 preempt
 standby 1 track xxxx
 no shutdown

*** RT-02 ***

interface xxxx
 ip address xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx
 standby version 2
 standby 1 ip xxx.xxx.xxx.xxx
 standby 1 preempt
 standby 1 track xxxx
 no shutdown
```

# EtherChannel (Routeur)

```
interface Port-channel1
 ip address xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx
 no shutdown
!
interface range xx/x-x
 channel-group 1
 no shutdown
```

# EtherChannel (Switch L3)

```
interface Port-channel1
 no switchport
 ip address xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx
 no shutdown
!
interface range xx/x-x
 no switchport
 channel-group 1 mode on
 no shutdown
!
interface Port-channel2
 switchport trunk encapsulation dot1q
 switchport mode trunk
!
interface range xx/x-x
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 2 mode on
```

# VTP

```
vtp domain xxx
vtp version 2
vtp password xxx
vtp mode server/client
```