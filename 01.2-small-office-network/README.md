# Proyecto 02: Red LAN de una oficina pequeña

## Descripción

Proyecto práctico desarrollado en Cisco Packet Tracer para diseñar y
configurar una red LAN básica para una pequeña oficina.

La red conecta dos computadoras, una laptop y un servidor mediante un switch y
un router. El router funciona como gateway y servidor DHCP. El servidor
proporciona los servicios DNS y HTTP internos.

## Objetivos

- Diseñar una red LAN funcional.
- Configurar un router Cisco 1941 como gateway.
- Configurar DHCP en el router.
- Asignar una IP estática al servidor.
- Configurar un servidor DNS interno.
- Habilitar un servicio HTTP.
- Verificar la conectividad entre los dispositivos.
- Documentar problemas y soluciones.

## Topología

PC-Administracion --+
PC-Soporte ---------+-- Switch-Office ---- Router-Office
Laptop-Recepcion ---+
Server-Office ------+

## Dispositivos utilizados

| Dispositivo       | Función                            |
| ----------------- | ---------------------------------- |
| Router Cisco 1941 | Gateway y servidor DHCP            |
| Switch Cisco 2960 | Conexión de los dispositivos       |
| PC-Administracion | Estación de trabajo administrativa |
| PC-Soporte        | Estación de trabajo de soporte     |
| Laptop-Recepcion  | Estación de trabajo de recepción   |
| Server-Office     | Servidor DNS y HTTP                |

## Conexiones

| Dispositivo       | Puerto del dispositivo | Puerto del switch |
|-------------------|------------------------|-------------------|
| Server-Office     | FastEthernet0          | Fa0/1             |
| PC-Administracion | FastEthernet0          | Fa0/2             |
| PC-Soporte        | FastEthernet0          | Fa0/3             |
| Laptop-Recepcion  | FastEthernet0          | Fa0/4             |
| Router-Office     | GigabitEthernet0/0     | Gi0/1             |

Todas las conexiones utilizaron cable Copper Straight-Through.

## Direccionamiento

| Elemento      | Dirección                        |
| ------------- | -------------------------------- |
| Red           | `192.168.50.0/24`                |
| Gateway       | `192.168.50.1`                   |
| Server-Office | `192.168.50.10`                  |
| Rango DHCP    | `192.168.50.21 - 192.168.50.254` |
| Broadcast     | `192.168.50.255`                 |

Las direcciones desde 192.168.50.1 hasta 192.168.50.20 fueron excluidas del
rango DHCP para reservarlas para el gateway, el servidor y futuras
configuraciones estáticas.

## Servicios implementados

### DHCP

El router entrega automáticamente a las computadoras y a la laptop:

- Dirección IP.
- Máscara de subred.
- Gateway predeterminado.
- Servidor DNS.

### DNS

Se configuró el siguiente registro:

intranet.office.local → 192.168.50.10

La resolución fue comprobada mediante el comando nslookup.

### HTTP

Se habilitó un servicio web interno en Server-Office.

## Pruebas realizadas

Se verificó que:

- Las computadoras reciben direcciones mediante DHCP.
- Los clientes pueden comunicarse con el gateway.
- Los dispositivos pueden comunicarse entre sí.
- El servidor puede ser alcanzado mediante su dirección IP.
- El nombre intranet.office.local se resuelve correctamente.
- No se detectaron conflictos de direcciones DHCP.

## Comandos de verificación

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

## Archivos del proyecto

- proyecto-02-red-lan-oficina.pkt: topología de Cisco Packet Tracer.
- proyecto-02-red-lan-oficina.txt: documentación completa del proyecto.
- README.md: resumen del proyecto para GitHub.

## Aprendizajes

- Configuración de una LAN básica.
- Uso de un router como gateway.
- Funcionamiento de DHCP.
- Uso de direcciones IP estáticas para servidores.
- Resolución de nombres mediante DNS.
- Verificación de conectividad con ping.
- Diagnóstico de problemas físicos y lógicos de red.
