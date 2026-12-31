PROYECTO 02 - RED LAN DE OFICINA PEQUENA
=========================================

Autor: Denzel Wong Raya
Herramienta: Cisco Packet Tracer
Nivel: Inicial
Fecha: 31-12-2026


1. INFORMACION DEL PROYECTO
---------------------------

Nombre del proyecto:
Red LAN de oficina pequena.


2. CONTEXTO
-----------

Una pequena empresa necesitaba implementar una red local para conectar los
 equipos utilizados en sus areas internas. Ademas de permitir la comunicacion
entre los dispositivos, la empresa requeria un servidor interno que ofreciera
resolucion de nombres mediante DNS y un servicio web basico mediante HTTP.


3. OBJETIVO
-----------

Disenar y configurar una red LAN pequena para una oficina, conectando dos
computadoras, una laptop y un servidor mediante un switch y un router.

Los objetivos tecnicos fueron:

- Configurar el router como gateway de la red.
- Utilizar el router como servidor DHCP.
- Configurar el servidor con una direccion IP estatica.
- Configurar el servidor para proporcionar resolucion de nombres mediante DNS.
- Habilitar un servicio HTTP interno.
- Comprobar la comunicacion entre los dispositivos mediante pruebas de red.


4. TOPOLOGIA
------------

La red esta formada por un router Cisco 1941, un switch Cisco 2960, dos
computadoras, una laptop y un servidor interno.

Todos los dispositivos pertenecen a la misma red LAN 192.168.50.0/24.

El switch funciona como punto central de conexion. El router proporciona el
gateway y el servicio DHCP. El servidor proporciona los servicios DNS y HTTP.


Diagrama logico:

PC-Administracion --+
PC-Soporte ---------+-- Switch-Office ---- Router-Office
Laptop-Recepcion ---+
Server-Office ------+


5. INVENTARIO DE DISPOSITIVOS
-----------------------------

Dispositivo              Funcion
---------------------------------------------------------------
Router Cisco 1941        Gateway y servidor DHCP
Switch Cisco 2960        Conexion de los dispositivos de la LAN
PC-Administracion        Estacion de trabajo administrativa
PC-Soporte                Estacion de trabajo de soporte
Laptop-Recepcion         Estacion de trabajo de recepcion
Server-Office            Servidor DNS y servidor HTTP interno


6. CONEXIONES DE LA TOPOLOGIA
------------------------------

Dispositivo           Puerto del dispositivo  Puerto del switch  Cable
------------------------------------------------------------------------
Server-Office         FastEthernet0           Fa0/1               Copper Straight-Through
PC-Administracion     FastEthernet0           Fa0/2               Copper Straight-Through
PC-Soporte            FastEthernet0           Fa0/3               Copper Straight-Through
Laptop-Recepcion      FastEthernet0           Fa0/4               Copper Straight-Through
Router-Office         GigabitEthernet0/0      Gi0/1               Copper Straight-Through


7. DISENO DE DIRECCIONAMIENTO
-----------------------------

La red utiliza la direccion 192.168.50.0/24.

Elemento                         Direccion o rango
---------------------------------------------------------------
Direccion de red                 192.168.50.0
Mascara de subred                255.255.255.0
Gateway                          192.168.50.1
Server-Office                    192.168.50.10
Rango reservado                  192.168.50.1 - 192.168.50.20
Rango DHCP disponible            192.168.50.21 - 192.168.50.254
Direccion de broadcast           192.168.50.255

El router utiliza la direccion 192.168.50.1 como gateway de la red.

El servidor utiliza la direccion estatica 192.168.50.10 y tiene como gateway
192.168.50.1.

Las computadoras y la laptop reciben su configuracion automaticamente mediante
DHCP.


8. DECISIONES TECNICAS
----------------------

8.1 Uso de una sola red LAN

Se utilizo una sola red 192.168.50.0/24 porque el objetivo de esta practica era
reforzar los fundamentos de una LAN, DHCP, DNS y HTTP antes de incorporar
conceptos mas avanzados como VLAN, enlaces trunk y enrutamiento inter-VLAN.

8.2 Uso de DHCP para las estaciones de trabajo

Las computadoras y la laptop utilizan DHCP porque son dispositivos cliente que
pueden ser reemplazados, reconfigurados o trasladados. La asignacion automatica
reduce la configuracion manual y disminuye la posibilidad de errores de
 direccionamiento.

8.3 Uso de una IP estatica para el servidor

Server-Office utiliza la direccion 192.168.50.10 de forma estatica porque
proporciona los servicios DNS y HTTP. Estos servicios deben estar disponibles
en una direccion conocida y estable para que los clientes puedan encontrarlos
correctamente.

8.4 Conexion cableada de la laptop

La laptop se conecto mediante cable porque en esta practica representa un
puesto fijo de oficina. No todos los puestos donde se utilizan laptops
requieren una conexion inalambrica. La conectividad Wi-Fi queda como una
posible ampliacion futura.


9. CONFIGURACION DEL ROUTER
---------------------------

La interfaz G0/0 del router se configuro como gateway de la LAN.

Configuracion principal:

interface gigabitEthernet0/0
 ip address 192.168.50.1 255.255.255.0
 no shutdown

El router se configuro tambien como servidor DHCP.

Configuracion del rango reservado y del pool DHCP:

ip dhcp excluded-address 192.168.50.1 192.168.50.20
ip dhcp pool OFFICE-LAN
 network 192.168.50.0 255.255.255.0
 default-router 192.168.50.1
 dns-server 192.168.50.10

El rango entre 192.168.50.1 y 192.168.50.20 fue excluido para evitar que el
router entregue por DHCP las direcciones reservadas para el gateway, el
servidor y futuras configuraciones estaticas.


10. CONFIGURACION DEL SERVIDOR
------------------------------

Server-Office se configuro con los siguientes datos:

IP:       192.168.50.10
Mascara:  255.255.255.0
Gateway:  192.168.50.1

Tambien se habilitaron los servicios DNS y HTTP.

Registro DNS creado:

Nombre:    intranet.office.local
Direccion: 192.168.50.10
Tipo:      A Record

Este registro permite que los clientes consulten el nombre
intranet.office.local y obtengan la direccion IP del servidor.


11. PRUEBAS REALIZADAS
----------------------

11.1 Pruebas de conectividad

Se realizaron pruebas de ping desde las computadoras y se comprobo la
comunicacion con el gateway y entre los equipos de la red.

Resultado:

- Las computadoras respondieron correctamente al gateway.
- Los dispositivos pudieron comunicarse entre si.
- El servidor pudo ser alcanzado mediante su direccion IP.

11.2 Verificacion del servicio DHCP

Se ejecuto el comando:

show ip dhcp binding

Resultado obtenido:

192.168.50.21    0007.EC5A.696B    Automatic
192.168.50.22    0001.63A6.313E    Automatic
192.168.50.23    0010.11AA.0ACE    Automatic

Esto confirmo que tres clientes recibieron direcciones automaticamente desde
el router.

Tambien se verifico la configuracion del pool con:

show ip dhcp pool

Y se comprobo que no existieran conflictos mediante:

show ip dhcp conflict

No se detectaron conflictos de direcciones IP.

11.3 Prueba de resolucion DNS

Desde una computadora se ejecuto el comando:

nslookup intranet.office.local

Resultado obtenido:

Server:  192.168.50.10
Address: 192.168.50.10

Name:    intranet.office.local
Address: 192.168.50.10

La prueba confirmo que el cliente utilizo Server-Office como servidor DNS y
que el nombre intranet.office.local fue resuelto correctamente hacia
192.168.50.10.

11.4 Prueba del servicio HTTP

El servicio HTTP fue habilitado en Server-Office.

Validacion mediante navegador:
Pendiente de registrar en esta version del documento.


12. PROBLEMAS ENCONTRADOS Y SOLUCIONES
---------------------------------------

12.1 El gateway no respondia inicialmente

Al inicio, el enlace entre el router y el switch no estaba activo y la
interfaz del router no tenia configurada o activada correctamente su direccion
IP.

La solucion consistio en revisar la conexion fisica, verificar que el cable
utilizado fuera Copper Straight-Through, configurar la direccion
192.168.50.1 en G0/0 y activar la interfaz con no shutdown.

12.2 Error de escritura al configurar DHCP

Durante la configuracion se escribio inicialmente:

defaut-router 192.168.50.1

El router rechazo el comando porque estaba escrito incorrectamente. Se corrigio
por:

default-router 192.168.50.1

Despues de la correccion, el gateway quedo incluido en la configuracion DHCP.

12.3 Interpretacion del contador de exclusiones DHCP

El comando show ip dhcp pool mostro una exclusion, aunque el rango configurado
abarca varias direcciones. La configuracion real se verifico mediante:

show running-config | section dhcp

La salida confirmo que el rango completo 192.168.50.1 a 192.168.50.20 estaba
excluido correctamente.


13. RESULTADO FINAL
-------------------

Se construyo una red LAN funcional para una pequena oficina.

El router proporciona conectividad de gateway y asignacion automatica de
 direcciones mediante DHCP. El servidor mantiene una direccion estatica y
proporciona servicios DNS y HTTP internos.

Las pruebas confirmaron que los clientes pueden:

- Obtener una direccion IP mediante DHCP.
- Comunicarse con el gateway.
- Comunicarse con otros dispositivos de la LAN.
- Resolver el nombre intranet.office.local mediante DNS.
- Acceder al servidor interno mediante su direccion IP.

La validacion de acceso HTTP mediante el nombre DNS queda pendiente de agregar
si aun no fue comprobada desde el navegador de Packet Tracer.


14. LECCIONES APRENDIDAS
------------------------

- El gateway de los clientes es la direccion IP de la interfaz del router que
  conecta con su red.
- El router no necesita un gateway para comunicarse con una red directamente
  conectada.
- DHCP permite automatizar la asignacion de IP, mascara y gateway.
- Los servidores que ofrecen servicios de red deben utilizar normalmente una
  direccion IP estable.
- DNS permite utilizar nombres en lugar de memorizar direcciones IP.
- Un ping exitoso al gateway confirma conectividad local, pero no comprueba por
  si solo que todos los servicios esten funcionando.
- Es importante distinguir entre problemas fisicos, como un enlace apagado, y
  problemas logicos, como una IP o gateway incorrectos.
- Separar el proyecto en etapas facilita el diagnostico y evita mezclar DHCP,
  DNS, HTTP y configuraciones mas avanzadas al mismo tiempo.


15. COMANDOS DE VERIFICACION UTILIZADOS
----------------------------------------

En el router:

show ip interface brief
show ip dhcp binding
show ip dhcp pool
show ip dhcp conflict
show running-config | section dhcp

En los clientes:

ipconfig
ping 192.168.50.1
ping 192.168.50.10
nslookup intranet.office.local

