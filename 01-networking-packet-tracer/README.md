# Proyecto 01: Diagnóstico de conectividad entre dos redes

## Descripción

Proyecto realizado en Cisco Packet Tracer para diseñar y diagnosticar una red pequeña compuesta por dos subredes conectadas mediante un router Cisco 1941.

## Objetivo

Configurar una red con dos segmentos diferentes, probar la conectividad entre ellos, identificar una falla de direccionamiento IP y documentar la solución.

## Topología

```text
PC1 — Switch1 — Router Cisco 1941 — Switch2 — PC2
```

## Tecnologías utilizadas

- IPv4
- Máscaras de subred
- Gateway predeterminado
- Switches
- Router Cisco 1941
- Comando `ping`
- Diagnóstico básico de redes
- Cisco Packet Tracer

## Problema identificado

La interfaz G0/1 del router tenía configurada la dirección:

```text
198.162.20.1
```

La dirección correcta debía ser:

```text
192.168.20.1
```

Esta diferencia impedía que PC2 alcanzara correctamente su gateway.

## Solución

Se corrigió la dirección IP de la interfaz G0/1:

```text
interface gigabitEthernet0/1
ip address 192.168.20.1 255.255.255.0
no shutdown
```

## Resultado

Después de corregir la configuración, PC1 y PC2 pudieron comunicarse correctamente entre ambas subredes.

Las pruebas finales finalizaron con:

```text
0% de pérdida de paquetes
```

## Documentación completa

La explicación detallada del diagnóstico, las pruebas y la solución se encuentra en:

[Ver documentación completa](documentation.md)

## Archivos del proyecto

- `documentation.md`: informe técnico completo.
- `project-01-network-diagnosis.pkt`: archivo del laboratorio en Packet Tracer.
- `evidence/`: capturas de la topología y las pruebas.
