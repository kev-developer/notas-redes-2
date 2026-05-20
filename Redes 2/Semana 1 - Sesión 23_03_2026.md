Repaso general de conceptos de redes 2

Se usó Cisco Packet Tracer para una conexión simple entre Router, Switch y PC

&nbsp;

Comandos:

## 1\. Antes de empezar: Conexión Física

Antes de escribir el primer `enable`, asegúrate de que los cables sean los correctos.

- **PC a Switch:** Cable directo (Straight-through) a cualquier puerto de acceso del switch (ej. FastEthernet 0/1).
    
- **Switch a Router:** Cable directo desde un puerto del switch al puerto `g0/0/0` del router que mencionas en tu lista.
    

* * *

## 2\. Configuración de la PC (Paso Crítico)

Este paso no se hace en la consola de comandos, sino en la interfaz de la PC (en Packet Tracer es en *Desktop > IP Configuration*). **Debes hacerlo justo después de configurar la interfaz del Router.**

**Datos que debes poner en la PC:**

- **IP Address:** 192.168.1.10 (Cualquiera en el rango que no sea la .1 o la .2).
    
- **Subnet Mask:** 255.255.255.0
    
- **Default Gateway:** 192.168.1.1 (Esta es la IP del Router. Si no pones esto, la PC no podrá salir de su red local ni llegar al Switch por SSH).
    

1.  PARA EL SWITCH:
    
    1.  Entrar al "Modo Maestro"
    
    enable configure terminal
    
    2.  Identidad y Seguridad Básica
    
    hostname SW-UPN (Le pones nombre al switch) enable secret cisco (Contraseña para entrar a configurar) service password-encryption (Esconde todas las contraseñas) banner motd # SOLO PERSONAL AUTORIZADO # (Aviso legal)
    
    3.  Seguridad del Cable (Consola)
    
    line console 0 password cisco123 login exit
    
    4.  Ponerle IP al Switch (VLAN 1)
    
    interface vlan 1 ip address 192.168.1.2 255.255.255.0 (Usa la IP que te dé el profe) no shutdown (Esto "prende" el puerto virtual) exit ip default-gateway 192.168.1.1 (La IP del router para salir a internet)
    
    5.  Configurar el SSH (Acceso Seguro)
    
    ip domain-name upn.edu.pe (Necesario para las llaves de seguridad) crypto key generate rsa (Dale "Enter" y escribe 1024 cuando te pregunte) username admin secret admin123 (Creas tu usuario para entrar desde lejos) ip ssh version 2 (Activa la versión más moderna y segura)
    
    6.  Activar el Acceso Remoto
    
    line vty 0 15 (Abre los canales para entrar por red) transport input ssh (Prohíbe el Telnet viejo; solo deja entrar por SSH) login local (Pide el usuario que creaste en el paso anterior) exit
    
    7.  ¡GUARDAR O MORIR!
    
    do copy running-config startup-config (Guarda todo en la memoria del switch para que no se borre al apagarlo)
    
    \------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ ------------------------------------------------------------------------------------------
    
2.  PARA EL ROUTER:
    
    1.  Entrar al "Modo Maestro"
    
    enable configure terminal
    
    2.  Configuración Básica Global
    
    hostname R-UPN (Nombre del router) enable secret cisco (Contraseña de seguridad) service password-encryption (Cifra todas las claves) banner motd # ACCESO RESTRINGIDO - UPN # (Aviso legal obligatorio)
    
    3.  Seguridad del Puerto de Consola
    
    line console 0 password cisco123 login exit
    
    4.  Configurar las Interfaces (GigabitEthernet)
    
    A diferencia del switch, aquí las interfaces vienen apagadas por defecto (shutdown). Tienes que prenderlas una por una: interface g0/0/0 (O la que indique tu topología) description Conexion a la LAN (Etiqueta para no perderte) ip address 192.168.1.1 255.255.255.0 (Dirección IPv4) ipv6 address 2001:db8:acad:1::1/64 (Dirección IPv6 si el profe lo pide) no shutdown (¡CRÍTICO! Esto activa la interfaz) exit
    
    5.  Configurar SSH para Acceso Remoto
    
    ip domain-name upn.edu.pe crypto key generate rsa (Escribe 1024 cuando pregunte) username admin secret admin123 (Tu usuario de acceso) ip ssh version 2
    
    6.  Activar Líneas Virtuales (VTY)
    
    line vty 0 4 transport input ssh (Solo permite entrar por SSH) login local exit
    
    7.  ¡GUARDAR CONFIGURACIÓN!
    
    do copy running-config startup-config (Para que no se borre nada al reiniciar)
    

&nbsp;

### Resumen de dónde insertar los pasos:

1.  **Físico:** Conectar cables.
    
2.  **Switch:** Ejecutar toda tu lista de comandos.
    
3.  **Router:** Ejecutar tu lista hasta **no shutdown** de la interfaz.
    
4.  **PC (NUEVO):** Configurar la IP estática y el Gateway en la computadora.
    
5.  **Router:** Terminar con la configuración de SSH y el guardado.
    
6.  **Pruebas:** Hacer los Pings desde la PC.