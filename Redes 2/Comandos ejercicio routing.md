R1:  
hostname r1  
int g0/0/1  
no shutdown  
exit  
int g0/0/1.5  
encapsulation dot1Q 5  
ip address 200.70.5.1 255.255.255.0  
exit  
int g0/0/1.6  
encapsulation dot1Q 6  
ip address 200.70.6.1 255.255.255.0  
exit  
int s0/1/1  
ip address 200.40.3.1 255.255.255.252  
no shutdown  
exit  
ip route 200.70.7.0 255.255.255.0 200.40.3.2  
ip route 200.70.8.0 255.255.255.0 200.40.3.2

R2:  
hostname r2  
int g0/0/1  
no shutdown  
exit  
int g0/0/1.7  
encapsulation dot1Q 7  
ip address 200.70.7.1 255.255.255.0  
exit  
int g0/0/1.8  
encapsulation dot1Q 8  
ip address 200.70.8.1 255.255.255.0  
exit  
int s0/1/0  
ip address 200.40.3.2 255.255.255.252  
no shutdown  
exit  
ip route 200.70.5.0 255.255.255.0 200.40.3.1  
ip route 200.70.6.0 255.255.255.0 200.40.3.1

S1:  
hostname s1  
vlan 5  
exit  
vlan 6  
exit  
int g1/0/24  
switchport mode trunk  
exit

S2:  
hostname s2  
vlan 7  
exit  
vlan 8  
exit  
int g1/0/24  
switchport mode trunk  
exit