# 1. Primera LAN y recorrido de un paquete

## Entorno

- Cisco Packet Tracer 9.0.1.
- Switches Cisco 2960-24TT, PC y servidor genéricos (PC-PT y Server-PT).

## Una sola red, sin router

Tres equipos (`PC-ADM`, `PC-TEC` y `SRV-NEXA`) conectados a un switch Cisco 2960, todos en `192.168.40.0/24` y sin puerta de enlace. Como están en la misma red, no hace falta router: el switch reenvía las tramas por la dirección MAC.

Con el modo simulación seguí un `ping` de principio a fin:

1. El equipo de origen no conoce la MAC del destino, así que primero manda una petición **ARP** a toda la red (broadcast).
2. Solo responde el equipo que tiene esa IP, y el switch aprende en qué puerto está cada uno.
3. Con la MAC ya conocida, sale el **ICMP Echo Request** (tipo 8) y vuelve el **Echo Reply** (tipo 0).

Algo que me costó ver al principio: si ya se había hecho un ping antes, la primera vez no aparece ARP porque la dirección ya está en la caché. Para verlo hay que empezar con la tabla limpia.

## Dos switches, cables y consola

En la segunda práctica la red crece a dos switches y se añade un PC de mantenimiento conectado por consola:

| Enlace | Cable |
|---|---|
| PC o servidor a switch | Directo (straight-through), son dispositivos distintos |
| Switch a switch | Cruzado (crossover), son dispositivos iguales |
| PC de mantenimiento a switch | Consola (RS-232), no es un enlace de datos sino para administrar el switch |

Desde la consola entré al CLI del switch y comprobé el estado de los puertos y la tabla MAC después de generar tráfico.
