# 4. Planificación del direccionamiento con VLSM y CIDR

Parte del examen teórico de RA3. Había que planificar las direcciones de una oficina nueva de NexaTech a partir de un único bloque /24, resumir varias redes en una sola con CIDR y decidir qué hacer cuando uno de los segmentos crece.

## El encargo

La oficina tiene el bloque `10.37.60.0/24` y tres segmentos. Las cifras incluyen la puerta de enlace de cada uno:

| Segmento | Interfaces |
|---|---|
| Sistemas | 58 |
| Administración | 27 |
| Gestión | 12 |

Las condiciones eran usar el prefijo más pequeño que sirva para cada segmento, asignar los bloques seguidos desde el principio del /24, de mayor a menor, y reservar la primera IP útil de cada red para la puerta de enlace.

## Cuántos bits de host necesita cada segmento

Empecé por el segmento más grande. Para cada uno busqué cuántos bits de host hacen falta con la fórmula 2ⁿ − 2, donde n son los bits de host y el −2 es por la dirección de red y la de broadcast.

| Segmento | Necesita | Bits que no llegan | Bits que sí llegan | Prefijo |
|---|---|---|---|---|
| Sistemas | 58 | 5 bits: 2⁵ − 2 = 30 | 6 bits: 2⁶ − 2 = 62 | /26 |
| Administración | 27 | 4 bits: 2⁴ − 2 = 14 | 5 bits: 2⁵ − 2 = 30 | /27 |
| Gestión | 12 | 3 bits: 2³ − 2 = 6 | 4 bits: 2⁴ − 2 = 14 | /28 |

Para cada prefijo saqué la máscara y el salto. Por ejemplo, en el /26 quedan 2 bits a 1 en el último octeto, `11000000` = 192, así que la máscara es `255.255.255.192` y el salto es 256 − 192 = 64. Cada red empieza justo después del broadcast de la anterior.

## El plan

| Segmento | Red | Máscara | Hosts útiles | Puerta de enlace | Broadcast |
|---|---|---|---|---|---|
| Sistemas | `10.37.60.0/26` | 255.255.255.192 | 62 (.1 a .62) | 10.37.60.1 | 10.37.60.63 |
| Administración | `10.37.60.64/27` | 255.255.255.224 | 30 (.65 a .94) | 10.37.60.65 | 10.37.60.95 |
| Gestión | `10.37.60.96/28` | 255.255.255.240 | 14 (.97 a .110) | 10.37.60.97 | 10.37.60.111 |

Para comprobar que las redes no se pisan:

- Cada una empieza justo donde acaba la anterior (.63 → .64 y .95 → .96).
- Cada una empieza en un múltiplo de su salto: 0 es múltiplo de 64, 64 de 32 y 96 de 16.
- En total se usan 64 + 32 + 16 = 112 direcciones de las 256 del /24, y quedan libres de la .112 a la .255 para crecer.

## Resumir cuatro redes en una (CIDR)

Otra sede tenía cuatro redes, `10.37.80.0/24`, `10.37.81.0/24`, `10.37.82.0/24` y `10.37.83.0/24`, y querían documentar las rutas con una sola red sin incluir ninguna dirección de más.

Las cuatro solo cambian en el tercer octeto, así que lo pasé a binario:

| Tercer octeto | Binario |
|---|---|
| 80 | 0101 00**00** |
| 81 | 0101 00**01** |
| 82 | 0101 00**10** |
| 83 | 0101 00**11** |

Los 6 primeros bits son iguales en las cuatro y solo cambian los 2 últimos. Con los 16 bits de `10.37` más esos 6, el prefijo es **/22** y la red resumida es **`10.37.80.0/22`**, que va de `10.37.80.0` a `10.37.83.255`.

Es un resumen válido porque los 2 bits que cambian dan 2² = 4 redes, justo la 80, 81, 82 y 83, ni una más ni una menos. Además 80 ÷ 4 = 20 da exacto, así que el bloque empieza justo en la 80.

## Si un segmento crece

En el mismo plan, Sistemas pasaba de 58 a 70 interfaces. Con 6 bits (62 hosts) ya no llega, así que necesita 7 bits: 2⁷ − 2 = 126, un **/25** con salto 128. Un /25 solo puede empezar en la .0 o en la .128.

- Mantener `10.37.60.0/25` no se puede: iría de la .0 a la .127 y se pisaría con Administración (.64 a .95) y Gestión (.96 a .111).
- Lo que sí se puede es mover Sistemas a **`10.37.60.128/25`**, que estaba libre: de la .128 a la .255, con la puerta de enlace en la .129 y el broadcast en la .255.

Mi decisión fue mover Sistemas a la .128/25. Administración y Gestión se quedan igual, pero los equipos de Sistemas tienen que cambiar de IP.
