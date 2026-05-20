Para intervlan se necesita un router o switch de capa 3

Router se comunica por el troncal de mayor velocidad

¿?: Para intervlan el switch tiene que aceptar vlans (algunos no aceptan)

Es switch de capa 3 cuando acepta enrutamiento

habilitamos enrutamiento con ip routing

comandos para subinterfaz:

interface G0/0.1

encapsulation dot1Q #

ip address 192.168.1.1 255.255.255.0

no shutdown

&nbsp;

Cuando un switch no tiene puerto de consola, significa que no es administrable

&nbsp;

Switch capa 3:

hace forwarding entre vlans mas rapido (lo hace via hardware (chips ASIC))

recomendado uso en campus debido a poca capacidad en su tabla de rutas

Tecnologias Edge limitadas

Se encuentra mas en LAN

tiene muchos puertos

Router:

Hace (tradicionalmente) forwarding por software

Su tabla de rutas tiene mayor capacidad

Mayor capacidad de routing dinamico

Permite conectividad serial, xDSL, 5G, etc (permite acceso mas tipos de WAN)

Gran capacidad de Tecnologias Edge

se encentra mas en WAN

tiene pocos puertos

&nbsp;

Tambien existe Switch de capa 3 Lite / Switch de capa 2+

es un switch que permite enrutamiento y gateway, pero solo soporta routing estatico. Se encuentra en entornos pequeños ya que ofrece oportunidades limitadas

&nbsp;

Forwarding: reenviar datos de un puerto a otro (investigar mas)

&nbsp;

&nbsp;