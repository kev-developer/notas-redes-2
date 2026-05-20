DHCP? protocolo de red para asignar ips de manera dinámica

dhcp se hace a través de routers, servidores, firewall,

No todos los switch de capa 3 aceptan dhcp

&nbsp;

Los servidores siempre llevan ip estática, NO dinamica

DNS de google: 8.8.8.8

DHCPv6 es para ipv6

Para habilitar en servidor, primero encendemos el dhcp

![3eee96393f8b1d5a9a5f69fd5580438d.png](../_resources/3eee96393f8b1d5a9a5f69fd5580438d.png)

Agregamos gateway y DNS

![129fa52b4e847bb04b0051a5590d6293.png](../_resources/129fa52b4e847bb04b0051a5590d6293.png)

Ponemos la primera IP para dispositivos finales

![0a22e8b95bf94bf3c1238fa92b0200c7.png](../_resources/0a22e8b95bf94bf3c1238fa92b0200c7.png)

Maxima cantidad de dispositivos finales:

![8d5f38f63ae0b27de0bd0ba4eb43195a.png](../_resources/8d5f38f63ae0b27de0bd0ba4eb43195a.png)

Darle a SAVE para guardar

![b12aa3fa09af318bc23fb28a90d29125.png](../_resources/b12aa3fa09af318bc23fb28a90d29125.png)

&nbsp;

En los dispositivos finales marcamos DHCP en la pestaña de asignacion de ips

![17c99fe4df42b0faa4d7a6ba6d7aacdc.png](../_resources/17c99fe4df42b0faa4d7a6ba6d7aacdc.png)

![5718e7f75975c72d98681ad2ac367be0.png](../_resources/5718e7f75975c72d98681ad2ac367be0.png)

Nota: Hize el procedimiento y me salió error de APIPA, al volver a prender y apagar el dhcp en el dispositivo final 3 veces se arregló solo. Bajo otro intento, se arregló al dejarlo marcado y esperar 30 segundos aprox.

![aafc38d55325f54e8e082f3460f24630.png](../_resources/aafc38d55325f54e8e082f3460f24630.png)

Para intervlan:

![db7508447404dc858e240bfa431471a7.png](../_resources/db7508447404dc858e240bfa431471a7.png)

Quitamos el serverPool

![2f1adcf6566ae5be6b296c4cd9dab17c.png](../_resources/2f1adcf6566ae5be6b296c4cd9dab17c.png)

&nbsp;

En todas las subinterfaces creadas en el router ponemos:

ip helper-address 192.168.0.254 (reemplarar esta ip por la ip que se ha colocado al servidor)

&nbsp;

&nbsp;

No poner enlace troncal de switch a server

&nbsp;

Ejercicio de clase:

[Semana 7 - repaso y dhcp con router.pkt](../_resources/Semana%207%20-%20repaso%20y%20dhcp%20con%20router.pkt)

![b75fb09c5197fa00eae4c96c10f846f7.png](../_resources/b75fb09c5197fa00eae4c96c10f846f7.png)

Pasos:

\----------------------------------------------------------

switch 1 & 2:

\- creamos vlans (vlan 10; name; vlan 20; name)

\- asignamos trunk y acces a los puertos, en el troncal que va al router no poner allowed all porque envia tambien la 1

\----------------------------------------------------------

switch 1 & 2:

\- channel-group 1 mode desirable

\- switchport mode trunk

\-  (se puede agregar trunk allowed si se desea)

\----------------------------------------------------------

switch 1 & 2:

\- spaning-tree mode rapid

\- stp portfast

\----------------------------------------------------------

router:

interface G0:no shutdown

subinterfaces: encapsulation & ip address & no shutdown

\----------------------------------------------------------

router:

ip dhcp pool &lt;name&gt;

\> network &lt;ip red&gt; &lt;mascara&gt; (192.168.10.0)

\> default-router &lt;ip router&gt; (192.168.10.1)

\> dns-server 8.8.8.8

ip dhcp excluded-address

\----------------------------------------------------------

En todas las subinterfaces creadas en el router ponemos:

ip helper-address 192.168.0.254 (reemplarar esta ip por la ip que se ha colocado al servidor)

\----------------------------------------------------------

encendemos dhcp en dispositivos finales

\----------------------------------------------------------

show ip dhcp pool

show ip dhcp binding (ver ips generadas con dhcp)

&nbsp;

&nbsp;