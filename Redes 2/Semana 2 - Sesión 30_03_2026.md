enlace troncal:

<span style="color: #eef0ff;">conexión de red física y lógica diseñada para transportar tráfico de múltiples VLANs simultáneamente entre dos dispositivos de red</span>

<span style="color: #eef0ff;">Hay un dominio por red</span>

<span style="color: #eef0ff;">un puerto es una interfaz física</span>

<span style="color: #eef0ff;">que es MAC: dirección única/física de un dispositivo</span>

<span style="color: #eef0ff;">Se hace una tabla de direcciones MAC cuando.. hay multiples dispositivos en una red, pensar en ello como una bd</span>

<span style="color: #eef0ff;">Comunicacion entre dispositivos en un switch: necesito saber el mac de origen y destino  
</span>

<span style="color: #eef0ff;">Este proceso envia tramas mediante la tabla de direcciones mac</span>

<span style="color: #eef0ff;"><img src="../_resources/df68a2b670e699f255682132c6837bdc.png" alt="df68a2b670e699f255682132c6837bdc.png" width="271" height="218" class="jop-noMdConv"></span>

<span style="color: #eef0ff;">1\. Dir MAC origen</span>

<span style="color: #eef0ff;">2\. Solicitud de MAC de origen a switch</span>

<span style="color: #eef0ff;">3\. Si switch no tiene MAC en su tabla, busca en todos los puertos</span>

<span style="color: #eef0ff;">4\. Se hace el proceso de vuelta</span>

&nbsp;

<span style="color: #eef0ff;">Las VLAN van en los switches, no en los routers (se puede pero no es comun)</span>

<span style="color: #eef0ff;">VLAN1 viene de fabrica en los dispositivos switch</span>

<span style="color: #eef0ff;">Pueden haber 4096 VLANs y máximo 254 dispositivos en una red IPv4</span>

<span style="color: #eef0ff;">802.1Q es una etiqueta, enlace troncal? para enlaces</span>

<span style="color: #eef0ff;"><span style="color: #e6e8f0;">[SSH (Secure Shell)](https://www.google.com/search?q=SSH+%28Secure+Shell%29&sca_esv=8a2b3961d0fe4bf2&rlz=1C1ONGR_esPE1088PE1088&sxsrf=ANbL-n7nDC85p5mcKpb_AmR6Ppn3YRYYCg%3A1774905600289&ei=AOnKaeqkEcjZ1sQPpOL5-A0&biw=1258&bih=590&ved=2ahUKEwiUzaLRxsiTAxVfrpUCHf4iCw0QgK4QegQIARAB&uact=5&oq=que+es+ssh+y+telnet&gs_lp=Egxnd3Mtd2l6LXNlcnAiE3F1ZSBlcyBzc2ggeSB0ZWxuZXQyBRAAGIAEMgUQABjvBTIFEAAY7wUyBRAAGO8FSL4VUOEBWNsUcAN4AZABAJgB1QGgAfwNqgEGMC4xMC4xuAEDyAEA-AEBmAINoALADcICChAAGEcY1gQYsAPCAgQQIxgnwgIGEAAYFhgewgIIEAAYgAQYogTCAgUQIRigAZgDAIgGAZAGCJIHBTMuOS4xoAeEKrIHBTAuOS4xuAelDcIHCDAuMS4xMC4yyAdIgAgB&sclient=gws-wiz-serp&mstk=AUtExfB2WjBB3a5JGNs0AZ1RCtnwCPDNQLAwBaczjPromnL4lcdWWuKY16ZE3CVv_cZISskNgqCPHrRIW1b1DNw7yefEA_y0TcgMofgXNaGS0mTEGz_PcuuqSNA3quF70RSjhoGGcGqd_sY9CG020STIi7BxF2uI_gLSARsDfKtwtsErQRpn54wCWr8us9ppDMsZMJtnUWkY0Ky3W66eBgmUzAnMAhHzvk09pPLEq2GP6fWEbV9FwR3oYztjyZYD-goL4zmiuAZWrp30Mvaq2EmTP5oC&csui=3)</span> <span style="color: #e6e8f0;">y</span> <span style="color: #e6e8f0;">[Telnet](https://www.google.com/search?q=Telnet&sca_esv=8a2b3961d0fe4bf2&rlz=1C1ONGR_esPE1088PE1088&sxsrf=ANbL-n7nDC85p5mcKpb_AmR6Ppn3YRYYCg%3A1774905600289&ei=AOnKaeqkEcjZ1sQPpOL5-A0&biw=1258&bih=590&ved=2ahUKEwiUzaLRxsiTAxVfrpUCHf4iCw0QgK4QegQIARAC&uact=5&oq=que+es+ssh+y+telnet&gs_lp=Egxnd3Mtd2l6LXNlcnAiE3F1ZSBlcyBzc2ggeSB0ZWxuZXQyBRAAGIAEMgUQABjvBTIFEAAY7wUyBRAAGO8FSL4VUOEBWNsUcAN4AZABAJgB1QGgAfwNqgEGMC4xMC4xuAEDyAEA-AEBmAINoALADcICChAAGEcY1gQYsAPCAgQQIxgnwgIGEAAYFhgewgIIEAAYgAQYogTCAgUQIRigAZgDAIgGAZAGCJIHBTMuOS4xoAeEKrIHBTAuOS4xuAelDcIHCDAuMS4xMC4yyAdIgAgB&sclient=gws-wiz-serp&mstk=AUtExfB2WjBB3a5JGNs0AZ1RCtnwCPDNQLAwBaczjPromnL4lcdWWuKY16ZE3CVv_cZISskNgqCPHrRIW1b1DNw7yefEA_y0TcgMofgXNaGS0mTEGz_PcuuqSNA3quF70RSjhoGGcGqd_sY9CG020STIi7BxF2uI_gLSARsDfKtwtsErQRpn54wCWr8us9ppDMsZMJtnUWkY0Ky3W66eBgmUzAnMAhHzvk09pPLEq2GP6fWEbV9FwR3oYztjyZYD-goL4zmiuAZWrp30Mvaq2EmTP5oC&csui=3)</span> <span style="color: #e6e8f0;">son</span> ==protocolos de red para acceder y gestionar dispositivos remotos por línea de comandos==</span>

Tipos de VLAN:

\- predeterminada

\- de datos

\- nativa

\- de administracion

\- de voz

&nbsp;Datos de practica:

VLAN 2 - PROFESORES

VLAN 3 - ALUMNOS

VLAN 4 - ADMINISTRATIVOS

VLAN 2 - 192.168.2.0 /29

VLAN 3 - 192.168.3.0 /28

VLAN 4 - 192.168.4.0 /27

VLAN 2 - F0/2 F0/5 F0/6

VLAN 3 - F0/3 F0/7 F0/8

VLAN 4 - F0/4 F0/15 F0/16

\--------------------------------------------------------------

Comandos para crear VLAN y asignarle un puerto

vlan 2 (crear vlan numero 2)  
name PROFESORES (nombre de vlan)  
exit

interface vlan 2  
ip address 192.168.2.1 255.255.255.0 (ip de la vlan)  
no shutdown  
exit

conf term  
interface F0/2 (accedo al puerto que quiero cambiar)  
switchport mode Access (modo acceso para dispositivos finales)  
switchport Access vlan 2  
exit  
end

&nbsp;Para mostrar cambios de ip en vlans:

show ip interface brief  
show ip interface vlan 2

do copy running-config startup-config

&nbsp;

![8e647a8d0606beb1516426b259d58d9a.png](../_resources/8e647a8d0606beb1516426b259d58d9a.png)

&nbsp;

Para cambiar el enlace de switch a switch como troncal (para hacer ping entre pcs de un mismo vlan en difs redes), se usa en ambas:

interface G0/1 (puerto donde esta enlaazado al otro switch)

switchport mode trunk (modo trunk para dispositivos intermedios)

exit

![2580887d41af910c0e09af49aa7fdff6.png](../_resources/2580887d41af910c0e09af49aa7fdff6.png)

Para limitar las conexiones por vlan:

En switch1:

interface G0/1

switchport trunk allowed vlan 2,3

Para permitir todos los vlan:

switchport trunk allowed vlan

&nbsp;

Para mostrar los enlaces troncales:

show interface trunk

&nbsp;