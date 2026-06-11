WLC:  Wireless LAN Controller

![c57706510a3e21bbea83b3f5eabc1659.png](../_resources/c57706510a3e21bbea83b3f5eabc1659.png)

Implementamos encapsulation en las subinterfaces

Por ser de administracion, en el router ponemos: encapsulation dot1Q 10 native

Implementamos DHCP en el router

&nbsp;

A las vlans de administracion le ponemos ip en el router con "interface vlan x"

&nbsp;

En el switch, tambien ponemos a la 10 como nativa con "switchport trunk native vlan 10"

&nbsp;

Etherchannel no siempre es de switch a switch, también se puede de switch a router (si es que el router tiene esa capacidad, pero son muy pocos los q lo tienen)

&nbsp;

Para configurar un WLC:

![4bc9301fc3d744731d4d482c97f17f7f.png](../_resources/4bc9301fc3d744731d4d482c97f17f7f.png)

Creamos los Wireless LANs para cada VLAN que tenemos, usamos autenticacion WPA2-PSK con contraseña de al menos 8 dígitos.

![8ec227432dd242b3489e685c501dac36.png](../_resources/8ec227432dd242b3489e685c501dac36.png)

Prendemos los AP conectando el cable en su interfaz visual

![9914b86e9b5a10d983f8cb590e71a11e.png](../_resources/9914b86e9b5a10d983f8cb590e71a11e.png)

&nbsp;

Debería aparecernos en Access Point despues de prender todos los APs

![c80faf324f6acfd8ce9337383a933438.png](../_resources/c80faf324f6acfd8ce9337383a933438.png)

&nbsp;

NOTA: Para el WLC es necesario darle un nombre diferente a cada equipo, sino lo reconoce todos los dispositivos como uno solo

&nbsp;

&nbsp;

Creamos los APGROUPS para cada Wireless  LAN que hemos creado antes

![c3e7a4ec209f8dee7a2400b149c3cc7b.png](../_resources/c3e7a4ec209f8dee7a2400b149c3cc7b.png)

&nbsp;

Para conectar los dispositivos finales:

Si son laptops:

1\. lo apago

2\. le quito el adaptador ethernet

![bdf3d4f1fa3e25f7d830106938e74ba6.png](../_resources/bdf3d4f1fa3e25f7d830106938e74ba6.png)

3\. Ponemos el modulo "PC300N donde estaba el ethernet

![8836f3994d4beb3adf841c1e759a084b.png](../_resources/8836f3994d4beb3adf841c1e759a084b.png)

4\. Prendemos la PC

5\. Vamos a PC Wireless

![eb4764cbd60be1413196307cf9e847fa.png](../_resources/eb4764cbd60be1413196307cf9e847fa.png)

6\. Vamos a Connect

![cf487b13f053ad4c2ac0ffacf530efdf.png](../_resources/cf487b13f053ad4c2ac0ffacf530efdf.png)

Seleccionamos la red y ponemos contraseña

![e4bd3694068cf3db45027d0dc01379af.png](../_resources/e4bd3694068cf3db45027d0dc01379af.png)

&nbsp;

Si son otros tipos de dispositivos:

![a099acd7a8a852bc4f7ce09002e756b5.png](../_resources/a099acd7a8a852bc4f7ce09002e756b5.png)

&nbsp;

Otro ejercicio con Spoofing

![d65c44d2c1b378fe10ed8941122b0efe.png](../_resources/d65c44d2c1b378fe10ed8941122b0efe.png)

&nbsp;

En el router:

interface G0/0

ip address 192.168.1.1 255.255.255.0

no shutdown

Configuramos un servidor dhcp

Probamos con un dispositivo

Creamos otro servidor dhcp (spoofing)

Al apagar el dhcp en el servidor original, el servidor con spoofing lo reemplaza

Por eso necesitamos Snooping

&nbsp;

NOTA:  para eliminar la ip actual de una laptop usamos "ipconfig /release", para solicitar otra usamos "ipconfig /renew"

En el switch:

ip dhcp snooping

accedemos a la interfaz en la que si confiamos para el dhcp (server)

ip dhcp snooping trust

&nbsp;

Ahora el otro servidor no puede poner DHCP

&nbsp;

ip arp inspection vlan 1 (estoy usando solo una vlan por eso la 1)

&nbsp;

ip arp inspection validate dst-mac

ip arp inspection validate src

ip arp inspection validate src-mac

&nbsp;

show run para verificar arp y snooping

&nbsp;

&nbsp;

&nbsp;

TEORIA...

WIFI: red inalámbrica (ocupa areas pequñas como 100 o 120m)

WiMAX: internet que llega a zonas rurales (puede ocupar areas grandes, hasta kilómetros)

![0bd090c786c9ee241a3864e6f26de90b.png](../_resources/0bd090c786c9ee241a3864e6f26de90b.png)

&nbsp;

inalámbricas 802.11

otras: 802.3

&nbsp;

WPA3 trabaja con wifi 6

![13c585645ed5edc473ee73b3f112f408.png](../_resources/13c585645ed5edc473ee73b3f112f408.png)

&nbsp;

!Pregunta de examen..

show ip route para ver direcciones de rutas

show mac-address-table ver tabla de direcciones mac

&nbsp;

&nbsp;

&nbsp;

&nbsp;