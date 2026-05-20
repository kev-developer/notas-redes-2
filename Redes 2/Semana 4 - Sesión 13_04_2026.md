repaso:

1\. crear vlans en switch

2\. agrego modo access y trunk en switch si necesario

3\. en router:

interface g0/1: (accedo al puerto al que quiero poner subinterfaces)

no shutdown (lo prendo)

interface g0/1.x: (accedo a la subinterfaz x del puerto g0/1)

encapsulation  dot1Q &lt;numVLAN&gt;

ip address 192.168.5.1 255.255.255.128

no shutdown (porsicacaso)

\>\__<

Para revisar, usar: show ip interface brief

4\. Asignar IP a los dispositivos finales