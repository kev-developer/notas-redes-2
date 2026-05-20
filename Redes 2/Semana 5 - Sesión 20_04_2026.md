Costos por velocidad:

- **//10 Gbps (10 Gigabit Ethernet):** 2 (el profe no mencionó este)
- **1 Gbps (Gigabit Ethernet):** 4 o 19 (dependiendo de si se usa 802.1w/largo o 802.1D/corto)
- **100 Mbps (Fast Ethernet):** 19
- **10 Mbps (Ethernet):** 100

&nbsp;

Para ver todo lo relacionado a STP (Esta tambien la MAC):

do show spanning-tree

&nbsp;

Para establecer el switch actual como bridge root en la vlan 1

spanning-tree vlan 1 root primary

&nbsp;

&nbsp;

Portfast permite una conexión de un nuevo dispositivo mas rápido

Portfast solo funciona para dispositivos finales, para ponerlo se accede a un puerto y se pone el comando

interface &lt;puerto&gt;

spanning-tree portfast

&nbsp;

Para cambiar a RSTP en lugar de STP usamos:

spanning-tree mode rapid-pvst

&nbsp;

EtherChannel es para evitar tolerancia a fallos

EtherChannel tiene maximo 8 puertos

El Switch 2960 solo soporta 6 puertos

&nbsp;

&nbsp;

![46cd56e47a2d6c3ba607da0be4ad84ee.png](../_resources/46cd56e47a2d6c3ba607da0be4ad84ee.png)

&nbsp;Protocolo PAgP es de cisco

Asignar vlan a troncal como nativa?:  
switchport trunk native vlan 99

&nbsp;

Para activar BPDUguard en un puerto...

interface &lt;puerto&gt;

spanning-tree bpduguard enable

&nbsp;

&nbsp;

en puerto...

channel-group 1 mode desirable

&nbsp;

En un mismo switch no se pueden crear grupos iguales, en switches diferentes da igual

&nbsp;

debug:

show etherchannel

&nbsp;

&nbsp;