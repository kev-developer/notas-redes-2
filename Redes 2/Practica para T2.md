&nbsp;

[Practica para T2.pkt](../_resources/Practica%20para%20T2.pkt)

![e1c9d629a6bd2c73f275d6d49d389f7a.png](../_resources/e1c9d629a6bd2c73f275d6d49d389f7a-1.png)

VLAN10: 192.168.10.0 /24

VLAN20: 192.168.20.0 /24

VLAN10: LIMA

VLAN20: CAJAMARCA

&nbsp;

\- Creamos las vlans en los switch

vlan 10

name LIMA

vlan 20

name CAJAMARCA

&nbsp;

\- Configuramos puertos para acceso F0/10,F0/20:

switchport mode access

switchport acces vlan 10|20

no shutdown

&nbsp;

\- Configuramos puertos para etherchannel F0/1,F0/2:

switchport mode trunk

channel-group 1 mode desirable

no shutdown

&nbsp;

\- Configuramos puertos para router G0/1,G0/2:

switchport mode trunk

switchport trunk allowed vlan 10,20

no shutdown

&nbsp;

\- misma configuración para el otro switch

\- configuramos los routers:

interface G0/0

no shutdown

&nbsp;

\-subinterfaces:

encapsulation dot1Q 10|20

ip address 192.168.10|20.2|3 255.255.255.0

no shutdown

standby version 2

standby 1 ip 192.168.10|20.1

standby 1 priority 100

standby preempt

no shutdown

&nbsp;

\- asignamos ips a las pcs

&nbsp;

\-------------------------------------------------------------------------------------------------------------------------------------------

\- si pide DHCP en el/los router/s:

router:

ip dhcp pool &lt;name&gt;

\> network &lt;ip red&gt; &lt;mascara&gt; (192.168.10.0)

\> default-router &lt;ip router&gt; (192.168.10.1)

\> dns-server 8.8.8.8

ip dhcp excluded-address

En todas las subinterfaces creadas en el router ponemos:

ip helper-address 192.168.0.254 (reemplarar esta ip por la ip que se ha colocado al servidor)

\-------------------------------------------------------------------------------------------------------------------------------------------

\- Si pide STP, poner en los switches:

spanning-tree mode rapid-pvst

\-------------------------------------------------------------------------------------------------------------------------------------------

\- Si pide portfast:

interface range F0/10,F0/20  
spanning-tree portfast

\-------------------------------------------------------------------------------------------------------------------------------------------

\- Si pide bpduguard

interface range F0/10,F0/20

spanning-tree bpduguard enable

\-------------------------------------------------------------------------------------------------------------------------------------------

\- Si pide quitar interfaces en desuso...

\- en los switch:

vlan 99

name nativa

vlan 300

name puertos_libres

exit

Para mover los puertos a esa vlan usamos:

switchport access vlan 300  (NO USAR MODE ACCESS)

&nbsp;

En el puerto relacionado al router lo pasamos a la vlan nativa (99)

switchport access vlan 99 (NO USAR MODE ACCESS)

\-------------------------------------------------------------------------------------------------------------------------------------------

\- Si pide seguridad de puertos, ponemos en los puertos de los switch:

switchport port-security

switchport port-security maximum 1 (para trabajar solo con 1 mac)

switchport port-security violation shutdown

switchport port-security mac-address sticky

\-hacer ping desde todos los dispositivos finales

show mac address-table

\-------------------------------------------------------------------------------------------------------------------------------------------

Si pide contraseñas:

enable secret P@ssw0rd

line con 0

password P@ssw0rdConsola

login

logging synchronous (evita que los mensajes del sistema interrumpan lo que estás escribiendo.)

exit

service password-encryption

\-------------------------------------------------------------------------------------------------------------------------------------------

Si pide ssh:

ip domain-name miempresa.local

username admin privilege 15 secret P@ssw0rd

crypto key generate rsa

ip ssh version 2

line vty 0 15

transport input ssh

login local

exit

&nbsp;

&nbsp;

&nbsp;

&nbsp;