Ejercicio de clase:

![ef5e0917db1320e4044a6e7641c452bc.png](../_resources/ef5e0917db1320e4044a6e7641c452bc.png)

![b01c10f106f1590a11cebd84a2f1923e.png](../_resources/b01c10f106f1590a11cebd84a2f1923e.png)

&nbsp;

![530c209093bf5cb9a0ba22857cb793cc.png](../_resources/530c209093bf5cb9a0ba22857cb793cc.png)

&nbsp;

Paso a paso:

En los switch:

Creamos las vlans

ponemos switchport mode access y trunk donde sea necesario

A los puertos de switch conectados a un router ponemos:  
switchport trunk allowed vlan 17,18 (Importante no poner vlan 1 o vlan all)

no shutdown

En los puertos con etherchannel:

channel-group

&nbsp;

En los routers:

Accedo a cada subinterfaz de los vlans:

encapsulation

ip address

no shutdown

standby version 2

standby 1 ip &lt;ip de router virtual&gt; (la ip del router virtual cambia para cada vlan pero es igual entre diferentes routers fisicos)

standby 1 priority 100

standby preempt

no shutdown

&nbsp;

Finalmente:

en los dispositivos finales cambio mi ip para que este en la vlan correcta

\--------------------

para seguridad en puertos:

switchport port-security

switchport port-security maximum 1 (para trabajar solo con 1 mac)

&nbsp;

![953f6151c8757235200eeee66804d27a.png](../_resources/953f6151c8757235200eeee66804d27a.png)

protect va a solamente proteger y restrict va a  proteger y mandar logs. con shutdown hacemos que se apague el switch

![e022f4b41aab1df5c3c7124a24dc7451.png](../_resources/e022f4b41aab1df5c3c7124a24dc7451.png)

H.H.H: permite ingresar de manera manual que direcciones mac voy a permitir

sticky: hace que el switch aprenda las mac de manera automatica

&nbsp;

Nota: no olvidar poner ip a todos los dispositivos (también el dispositivo externo)

Para ver las direcciones mac a las que esta conectado el switch ponemos:

show mac address-table

&nbsp;

Al hacer un ping desde un mac deconocido ahora me hace shutdown al puerto

![fa8b4bbf5f89fd0d3c4b11966449c74c.png](../_resources/fa8b4bbf5f89fd0d3c4b11966449c74c.png)

&nbsp;

Para volver a activar el puerto ponemos en su interface:

shutdown

no shutdown

&nbsp;

Una vlan nativa es la que transforma trafico sin etiquetar

&nbsp;

&nbsp;

Para que no se pongan todos los puertos al vlan por defecto (1), creamos una vlan nativa (99) y una vlan donde iran los puertos libres (300 por ejemplo)

&nbsp;

Para mover los puertos a esa vlan usamos:

switchport access vlan 300  (NO USAR MODE ACCESS)

&nbsp;

En el puerto relacionado al router lo pasamos a la vlan nativa (99)

switchport access vlan 99 (NO USAR MODE ACCESS)

&nbsp;

Debemos volver a implementar los comandos de seguridad de puertos despues de esto...

&nbsp;

&nbsp;

El SERVER VA CONECTADO AL ROUTER, NO AL SWITCH

![3e302441a573736dfaa9446467b26ae4.png](../_resources/3e302441a573736dfaa9446467b26ae4.png)

&nbsp;

&nbsp;