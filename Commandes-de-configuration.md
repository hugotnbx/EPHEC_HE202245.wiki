# Routeur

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
 ip address xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx
 no shutdown
 ip nat inside
!
interface xxxx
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
ip route 0.0.0.0 0.0.0.0 xxxx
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


# RIP (Routeur - Switch L3)

```
router rip
 version 2
 network xxx.xxx.xxx.xxx
 passive-interface vlan xx
 passive-interface xxxx
 default-information originate
```


# OSPF (Routeur - Switch L3)

```
router ospf 1
 auto-cost reference-bandwidth 1000
 network xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx area 0
 network xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx area 0
 passive-interface xxxx
 passive-interface vlan xx
 default-information originate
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