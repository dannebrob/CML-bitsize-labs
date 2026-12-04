! replace xxx with correct values
!
hostname PExxx
!
no ip domain lookup
ip domain name lab.local
!
vrf definition MGMT
 address-family ipv4
 exit-address-family
!
interface Ethernet0/0
 description MGMT to external connector
 vrf forwarding MGMT
 ip address 10.10.10.xx 255.255.255.0
 no shutdown
!
ip route vrf MGMT 0.0.0.0 0.0.0.0 10.10.10.1
!
enable secret LabEnable123!
username admin privilege 15 secret LabNetops123!
!
crypto key generate rsa modulus 2048
ip ssh version 2
!
line con 0
 logging synchronous
line vty 0 4
 login local
 transport input ssh
 exec-timeout 15 0
