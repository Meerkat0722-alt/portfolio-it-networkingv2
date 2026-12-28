# Diagnóstico de conectividad entre dos redes

## Información del proyecto

- **Proyecto:** 01 - Networking con Cisco Packet Tracer
- **Autor:** Denzel Wong Raya
- **Fecha:** 2026-12-28
- **Herramienta:** Cisco Packet Tracer
- **Nivel:** Inicial

## Objetivo

Diseñar una red pequeña con dos subredes conectadas mediante un router, realizar pruebas de conectividad, identificar una falla y documentar la solución aplicada.

## Topología

```text
PC1 — Switch1 — Router Cisco 1941 — Switch2 — PC2
```

## Tecnologías y conceptos

- IPv4
- Máscaras de subred
- Gateway predeterminado
- Switches
- Routers
- Comando `ping`
- Diagnóstico de conectividad

## Configuración planificada

| Dispositivo | Interfaz | Dirección IP | Máscara | Gateway |
|---|---|---|---|---|
| PC1 | FastEthernet0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| Router | G0/0 | 192.168.10.1 | 255.255.255.0 | N/A |
| Router | G0/1 | 192.168.20.1 | 255.255.255.0 | N/A |
| PC2 | FastEthernet0 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |

## Estado inicial antes de la configuración

- Las interfaces G0/0 y G0/1 del router estaban apagadas.
- Las interfaces no tenían direcciones IP configuradas.
- Los enlaces entre los switches y el router aparecían en rojo.
- PC1 y PC2 todavía no tenían una configuración IP completa.

## Construcción de la topología

Se construyó una topología con dos redes locales conectadas mediante un router Cisco 1941.

### Dispositivos

- PC1
- Switch1
- Router Cisco 1941
- Switch2
- PC2

### Conexiones

- PC1 conectado a Switch1.
- Switch1 conectado a la interfaz G0/0 del router.
- La interfaz G0/1 del router conectada a Switch2.
- PC2 conectado a Switch2.

### Acción inicial realizada

Se configuraron las interfaces G0/0 y G0/1 con las direcciones IP planificadas y se activaron mediante el comando `no shutdown`.

## Estado actual después de la configuración

### PC1

- **IP:** 192.168.10.10
- **Máscara:** 255.255.255.0
- **Gateway:** 192.168.10.1

### PC2

- **IP:** 192.168.20.10
- **Máscara:** 255.255.255.0
- **Gateway:** 192.168.20.1

### Router G0/0

- **IP:** 192.168.10.1/24
- **Estado:** `up/up`

### Router G0/1

- **IP:** 192.168.20.1/24
- **Estado:** `up/up`

- Todos los enlaces aparecen en verde.
- El archivo `.pkt` fue guardado.
- Se tomó una captura de la topología.

Las interfaces del router están activas y las computadoras tienen configuradas las direcciones IP, las máscaras y los gateways definidos en el diseño.

## Validación inicial

### Pruebas realizadas desde PC1

| Destino | Comando | Resultado |
|---|---|---|
| Gateway de PC1 | `ping 192.168.10.1` | Exitoso: 4 respuestas recibidas, 0 % de pérdida. |
| Interfaz G0/1 del router | `ping 192.168.20.1` | Fallido: 0 respuestas recibidas, 100 % de pérdida. |
| PC2 | `ping 192.168.20.10` | Fallido: 0 respuestas recibidas, 100 % de pérdida. |

### Pruebas realizadas desde PC2

| Destino | Comando | Resultado |
|---|---|---|
| Gateway de PC2 | `ping 192.168.20.1` | Fallido: 0 respuestas recibidas, 100 % de pérdida. |
| Interfaz G0/0 del router | `ping 192.168.10.1` | Fallido: 0 respuestas recibidas, 100 % de pérdida. |
| PC1 | `ping 192.168.10.10` | Fallido: 0 respuestas recibidas, 100 % de pérdida. |

## Hallazgos

### Hallazgo inicial: la Red B no respondía

Las pruebas realizadas desde PC1 y PC2 mostraron que la Red A respondía correctamente, pero la Red B no era accesible.

PC1 podía comunicarse con la interfaz G0/0 del router (`192.168.10.1`), pero no podía comunicarse con la interfaz G0/1 (`192.168.20.1`) ni con PC2 (`192.168.20.10`).

PC2 no podía comunicarse con su gateway, con la interfaz G0/0 del router ni con PC1.

#### Evidencia

- PC1 → `192.168.10.1`: exitoso, 0 % de pérdida.
- PC1 → `192.168.20.1`: fallido, 100 % de pérdida.
- PC1 → `192.168.20.10`: fallido, 100 % de pérdida.
- PC2 → `192.168.20.1`: fallido, 100 % de pérdida.
- PC2 → `192.168.10.1`: fallido, 100 % de pérdida.
- PC2 → `192.168.10.10`: fallido, 100 % de pérdida.

#### Hipótesis inicial

El problema parecía estar relacionado con la interfaz G0/1 del router, el enlace hacia Switch2 o la configuración de PC2.

Se revisó el estado de G0/1 y la configuración de PC2 antes de aplicar una corrección.

### Hallazgo 1: dirección IP incorrecta en G0/1

#### Evidencia

La interfaz G0/1 del router aparecía activa, pero tenía una dirección IP incorrecta:

```text
GigabitEthernet0/1  198.162.20.1  YES manual  up  up
```

El diseño requería la siguiente dirección:

```text
192.168.20.1
```

PC2 tenía configurado correctamente como gateway:

```text
192.168.20.1
```

#### Análisis

La interfaz física y el protocolo estaban activos, como demuestra el estado `up/up`. Sin embargo, la dirección IP configurada en el router no pertenecía a la red esperada por PC2.

PC2 intentaba comunicarse con `192.168.20.1`, pero el router tenía configurada la dirección `198.162.20.1`. Por esta diferencia, PC2 no podía alcanzar su gateway.

#### Causa raíz

Se configuró incorrectamente la dirección IP de la interfaz G0/1 del router. El valor `198.162.20.1` debía ser `192.168.20.1`.

## Solución aplicada

Se corrigió la dirección IP de G0/1 mediante los siguientes comandos:

```text
enable
configure terminal
interface gigabitEthernet0/1
ip address 192.168.20.1 255.255.255.0
no shutdown
exit
end
```

Después de la corrección, la interfaz G0/1 quedó activa con la dirección `192.168.20.1`.

## Validación final

Después de corregir la dirección IP de G0/1, se repitieron las pruebas de conectividad desde PC1 y PC2.

### Pruebas desde PC1

| Destino | Resultado | Pérdida |
|---|---|---|
| `192.168.20.1` | Exitoso | 0 % |
| `192.168.20.10` | Exitoso | 0 % |

### Pruebas desde PC2

| Destino | Resultado | Pérdida |
|---|---|---|
| `192.168.20.1` | Exitoso | 0 % |
| `192.168.10.1` | Exitoso | 0 % |
| `192.168.10.10` | Exitoso | 0 % |

La comunicación entre PC1 y PC2 se estableció correctamente. Ambas redes pudieron comunicarse mediante el router y no se observó pérdida de paquetes durante las pruebas finales.

### Estado final

- PC1 puede comunicarse con PC2.
- PC2 puede comunicarse con PC1.
- G0/0 se encuentra activa.
- G0/1 se encuentra activa.
- Los gateways están configurados correctamente.
- La conectividad entre las dos subredes funciona correctamente.

## Lecciones aprendidas

- Una interfaz puede aparecer como `up/up` y aun así tener una dirección IP incorrecta.
- El estado físico de una interfaz no garantiza que la configuración lógica sea correcta.
- Las direcciones IP de los gateways deben coincidir con las direcciones configuradas en las interfaces del router.
- Un error en un solo número puede impedir la comunicación entre redes completas.
- El diagnóstico debe realizarse de forma ordenada, desde el equipo local hasta la red remota.
- Las pruebas con `ping` ayudan a determinar en qué punto se interrumpe la comunicación.
- Es importante comparar la configuración planificada con la configuración real.
- La documentación debe incluir evidencia antes y después de aplicar una solución.

## Resumen del proyecto

Se diseñó una red pequeña compuesta por dos computadoras, dos switches y un router Cisco 1941. Cada computadora pertenecía a una subred diferente y el router se encargaba de permitir la comunicación entre ambas redes.

Durante la validación inicial se detectó que la interfaz G0/1 tenía configurada la dirección `198.162.20.1` en lugar de `192.168.20.1`. Esta inconsistencia impedía que PC2 alcanzara correctamente su gateway.

Después de corregir la dirección IP y verificar la configuración, todas las pruebas de conectividad finalizaron con 0 % de pérdida de paquetes.

## Estado del proyecto

**Completado**
