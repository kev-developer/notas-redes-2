En el caso de un switch conectado a un servidor, este no requiere las vlans a no ser que asignemos un server a un vlan

![807d99db63bb6e2ce05dd499d4f633bb.png](../_resources/807d99db63bb6e2ce05dd499d4f633bb.png)

en el router coloco la ip de la red

![7e85cad28b6167a6252a4b4fdee9802a.png](../_resources/7e85cad28b6167a6252a4b4fdee9802a.png)

&nbsp;

Para usar HTTP en un servidor, editamos los html...

![d5e2e70397beaa0ef6de6b530c10139f.png](../_resources/d5e2e70397beaa0ef6de6b530c10139f.png)

&nbsp;

Para DNS solamente ponemos el dominio y la ip a la que redirige

![418e139d0449d0cf076e5072b1f5d866.png](../_resources/418e139d0449d0cf076e5072b1f5d866.png)

Para probarlos usamos WebBrowser en una pc

![143f2744c745e2753f849706a8e84524.png](../_resources/143f2744c745e2753f849706a8e84524.png)

Ahi buscamos la ip y el dominio para corroborar ambos

&nbsp;

Para ftp necesitamos asignar un usuario y contraseña

![b14c1f1c3c1d293fdd859465c852faa7.png](../_resources/b14c1f1c3c1d293fdd859465c852faa7.png)

luego podemos loguearnos con las credenciales en cualquier pc

![250e7b92b83fd66b6180751d54877e4c.png](../_resources/250e7b92b83fd66b6180751d54877e4c.png)

&nbsp;

Para correos, podemos usar protocolos de entrada (SMTP) y salida (POP3)

![30040b7fd2951e4133fa5c7dd261349d.png](../_resources/30040b7fd2951e4133fa5c7dd261349d.png)

&nbsp;

Para probarlo, en una pc entramos a Email

![367cbcf33301a53bb9e8c97b42f8fc1e.png](../_resources/367cbcf33301a53bb9e8c97b42f8fc1e.png)

Colocamos nombres, correo con la ip del servidor de correo y las credenciales que ingresamos en el servidor de correo

&nbsp;

![d1bdcda32e19ed361c0a17336c17d58a.png](../_resources/d1bdcda32e19ed361c0a17336c17d58a.png)

despues de loguearnos podemos enviar correos a otras pcs mediante las direcciones de correo connfiguradas en el servidor. Escribimos un correo con "Compose", y actualizamos la lista de correos recibidos con "Receive". Si queremos cambiar alguna configuración del login, le damos a "Configure Mail".

![7816c90f8ae393d8731e463b925f8021.png](../_resources/7816c90f8ae393d8731e463b925f8021.png)

&nbsp;

&nbsp;

accedemos a la interfaz del puerto,

designamos una ip

standby version 1

standby 1 ip 10.0.1.254 (ip del router imaginario)

standby 1 timers 1 3 (1 es hello time y 3 es holdtime (tiempo para dar por muerto al principal))

standby 1 priority 100

standby 1 authentication md5 key-string TOKERTESH-KEY

&nbsp;

show standby  ||  show standby brief       para ver interfaz, grupo, etc

&nbsp;

Para el uso de FHRP se asume la existencia de un router virtual, este tiene su propia ip que deve ser asignada como default-gateway de los dispositivos finales

&nbsp;

&nbsp;

Ejercicio de clase:

![72e31c51d21ad4e376207ec949a9d006.png](../_resources/72e31c51d21ad4e376207ec949a9d006.png)

&nbsp;

&nbsp;

para un caso intervlan:

![96cf44ff842d1b027de9df48302ccaab.png](../_resources/96cf44ff842d1b027de9df48302ccaab.png)

En router:

accedo a subinterfaces..

enacpsulation

ip address

no shutdown

standby version 1

standby 1 ip 10.0.1.254 (ip del router imaginario)

standby 1 timers 1 3 (1 es hello time y 3 es holdtime (tiempo para dar por muerto al principal)) (opcional)

standby 1 priority 100

&nbsp;standby 1 preempt

&nbsp;

dar no shutdown a la interfaz que conecta al router