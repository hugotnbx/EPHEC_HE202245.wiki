# Routeur

```
enable
!
configure terminal
!
hostname xxxx
!
ip domain-name formation.lab
!
ip ssh version 2
!
line vty 0 4
 login local
 transport input ssh
!
crypto key generate rsa 
 1024
!
interface xxxx
 ip address xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx
 no shutdown
!
interface xxxx0/1
 no ip address
 no shutdown
!
interface xxxx0/1.1
 encapsulation dot1Q 1
 ip address xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx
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
ip ssh version 2
!
line vty 0 15
 login local
 transport input ssh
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
ip ssh version 2
!
line vty 0 4
 login local
 transport input ssh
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
 passive-interface xxxx0/1.1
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