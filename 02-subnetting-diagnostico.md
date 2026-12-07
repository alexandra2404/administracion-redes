# 2. Subnetting y diagnóstico de una máscara mal puesta

## Entorno

- Cisco Packet Tracer 9.0.1.
- Switch Cisco 2960-24TT.

## El diseño

La red del departamento de Documentación estaba planificada como `10.66.14.64/27`. Antes de configurar nada, los cálculos:

| Dato | Valor |
|---|---|
| Máscara | 255.255.255.224 |
| Tamaño de bloque | 32 |
| Dirección de red | 10.66.14.64 |
| Primer host | 10.66.14.65 |
| Último host | 10.66.14.94 |
| Broadcast | 10.66.14.95 |
| Hosts útiles | 30 |

## La incidencia

El enunciado tenía un dato mal a propósito, sin decir cuál, y había que configurarlo tal cual y encontrarlo con pruebas antes de corregir nada.

**Síntoma.** Casi todos los pings funcionaban, pero el servidor `SRV-DOC` solo se comunicaba con `PC-MEDIA` y no con los otros dos equipos.

**Hipótesis.** Si la IP del servidor estaba dentro del rango pero no llegaba a todos, el problema podía estar en la máscara: con una máscara incorrecta el servidor calcula mal cuál es su red local y cree que algunos equipos están fuera.

**Causa.** La máscara del servidor era `255.255.255.240` en vez de `255.255.255.224`, así que el servidor se situaba en la red `10.66.14.80` y no en la `10.66.14.64`. Con la que tenía, `PC-MEDIA` le caía dentro de su red y los otros dos no.

**Corrección.** Cambiar solo la máscara del servidor a `255.255.255.224`.

**Verificación.** Repetí la tabla de pings entre todos los equipos en los dos sentidos y todos respondían.

## Lo que aprendí

Que todos los equipos estén conectados al mismo switch no garantiza que se comuniquen. Si la máscara está mal configurada, aunque la IP concuerde con la red, el equipo puede pensar que algunos dispositivos no están en su red local.

También que un ping correcto entre dos equipos de la misma LAN demuestra que hay conectividad a nivel de red, que el enlace físico y el switch funcionan y que la configuración IP de los dos les permite verse. Lo que no demuestra es que los servicios o las aplicaciones funcionen, ni que haya salida a internet, porque ese ping no pasa por la puerta de enlace.
