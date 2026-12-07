# 5. Red conmutada redundante: VLAN, trunks, STP y seguridad de puerto

Examen práctico de RA3. En 90 minutos había que montar desde cero una red nueva para NexaTech que separara los equipos técnicos de los de gestión, permitiera administrar los switches y siguiera funcionando si caía el enlace directo entre dos de ellos. Sin router ni puerta de enlace.

## Entorno

- Cisco Packet Tracer.
- Tres switches Cisco 2960-24TT (IOS 15.0(2)SE4) en triángulo: `SW-CORE`, `SW-ACC` y `SW-RED`.
- Tres PC (`PC-ADMIN`, `PC-TEC`, `PC-LAB`) y un servidor de copias (`SRV-COPIES`).

## Direccionamiento

Con el bloque `10.37.80.0/24`, reservé la subred más pequeña posible para 20 interfaces técnicas (VLAN 10) y después para 10 de gestión (VLAN 99):

| VLAN | Red | Máscara | Hosts | Broadcast |
|---|---|---|---|---|
| 10 TECNICA | `10.37.80.0/27` | 255.255.255.224 | .1 a .30 | .31 |
| 99 GESTIO | `10.37.80.32/28` | 255.255.255.240 | .33 a .46 | .47 |

| Equipo | VLAN | IP |
|---|---|---|
| PC-TEC | 10 | 10.37.80.1/27 |
| PC-LAB | 10 | 10.37.80.2/27 |
| SW-CORE (SVI) | 99 | 10.37.80.33/28 |
| SW-ACC (SVI) | 99 | 10.37.80.34/28 |
| SW-RED (SVI) | 99 | 10.37.80.35/28 |
| PC-ADMIN | 99 | 10.37.80.36/28 |
| SRV-COPIES | 99 | 10.37.80.37/28 |

Cada equipo tiene una nota en el canvas con su IP, máscara, MAC, puerto y VLAN:

![Topología con los tres switches y las notas de cada equipo](capturas/05-topologia-vlan-stp.png)
*La red terminada. El enlace entre SW-RED y SW-ACC tiene un extremo en naranja porque STP lo bloquea.*

Entre PC y switch usé cable directo y entre switches cable cruzado. `PC-ADMIN` tiene además un cable de consola (RS232) al puerto Console de `SW-CORE`, que sirve para configurarlo sin IP pero no lleva tráfico de red.

## Administración de los switches

Los tres switches tienen su nombre, contraseña para el modo privilegiado y una IP de gestión en la interfaz virtual de la VLAN 99, nunca en un puerto físico. En `SW-ACC` configuré SSH versión 2 con un usuario local, y las líneas VTY solo aceptan SSH.

Por consola te conectas con un cable directamente al switch y no hace falta IP. Por SSH te conectas a través de la red, así que el switch necesita IP, usuario y claves RSA, y la sesión va cifrada.

![Sesión SSH desde PC-ADMIN a SW-ACC](capturas/05-ssh-sw-acc.png)
*Desde PC-ADMIN, `ssh -l admin 10.37.80.34`. El prompt `SW-ACC#` confirma que estoy en el switch remoto, y la interfaz Vlan99 está up/up con su IP.*

Al terminar guardé la configuración de los tres con `copy running-config startup-config`. Los cambios se hacen en la running-config, que está en RAM y se pierde al reiniciar. Al arrancar, el switch carga la startup-config, que está en la NVRAM. Comparando `show running-config` y `show startup-config` se ve si los cambios ya están guardados.

## VLAN y trunks

Creé las VLAN 10 TECNICA, 99 GESTIO y 999 NATIVA en los tres switches y asigné los puertos de los equipos:

| Switch | Puertos de acceso | Trunks |
|---|---|---|
| SW-CORE | Fa0/1 → 99 (PC-ADMIN), Fa0/2 → 10 (PC-TEC), Fa0/3 → 99 (SRV-COPIES) | Gi0/1 → SW-ACC, Gi0/2 → SW-RED |
| SW-ACC | Fa0/1 → 10 (PC-LAB) | Gi0/1 → SW-CORE, Gi0/2 → SW-RED |
| SW-RED | Ninguno | Gi0/1 → SW-CORE, Gi0/2 → SW-ACC |

Los seis extremos de los trunks solo dejan pasar las VLAN 10, 99 y 999, con la 999 como nativa.

![show vlan brief y show interfaces trunk en SW-CORE](capturas/05-vlan-trunk.png)
*En SW-CORE: las tres VLAN creadas con sus puertos, y los trunks Gi0/1 y Gi0/2 con nativa 999 y VLAN permitidas 10, 99 y 999.*

En un trunk, las tramas de cada VLAN viajan con una etiqueta que dice a qué VLAN pertenecen, y las que llegan sin etiqueta el switch las mete en la VLAN nativa. La VLAN de gestión y la nativa no son lo mismo: la de gestión es donde están las IP de los switches y los equipos que los administran, y la nativa no tiene IP ni equipos, solo indica en qué VLAN van las tramas sin etiqueta.

## Conectividad

| Origen → destino | Esperado | Resultado | Por qué |
|---|---|---|---|
| PC-TEC → PC-LAB | Éxito | Éxito | Los dos están en la VLAN 10 y en la misma red, y los trunks permiten la VLAN 10 |
| PC-ADMIN → SRV-COPIES | Éxito | Éxito | Los dos están en la VLAN 99 y en la red .32/28 |
| PC-ADMIN → SW-ACC | Éxito | Éxito | La SVI de SW-ACC está en la VLAN 99, en la misma red que PC-ADMIN |
| PC-ADMIN → PC-LAB | Fallo | Fallo | VLAN y redes distintas, y no hay router |

![Ping correcto y ping fallido desde PC-ADMIN](capturas/05-ping-vlans.png)
*Desde PC-ADMIN, el ping a SRV-COPIES funciona y el ping a PC-LAB, que está en otra VLAN y otra red, falla.*

Después de generar tráfico entre PC-TEC y PC-LAB, la MAC de PC-LAB (`00d0.bc77.9722`) aparece en la tabla MAC de SW-CORE y en la tabla ARP de PC-TEC. SW-CORE la aprende por Gi0/1 porque STP tiene activo el enlace directo con SW-ACC y bloqueado el puerto Gi0/2 de SW-RED.

![Tabla MAC de SW-CORE](capturas/05-tabla-mac.png)
*La entrada de PC-LAB está en la VLAN 10, como DYNAMIC, aprendida por Gi0/1.*

En el modo simulación, con los filtros ARP e ICMP, el paquete va de PC-TEC a SW-CORE, SW-ACC y PC-LAB, y la respuesta vuelve por el mismo camino. Las IP y MAC de origen y destino no cambian al pasar por los switches. No sale ARP porque PC-TEC ya tenía la MAC de PC-LAB de la prueba anterior.

![Simulación ICMP y detalle de la PDU en SW-ACC](capturas/05-simulacion-pdu.png)
*El detalle de la PDU en SW-ACC muestra IP de origen 10.37.80.1, IP de destino 10.37.80.2 y las MAC de PC-TEC y PC-LAB sin cambios.*

## STP y redundancia

Con `show spanning-tree vlan 10` vi que el puente raíz era SW-CORE: los tres tenían la misma prioridad (32778) y gana el de MAC más baja. El puerto que no reenvía es Gi0/2 de SW-RED, con rol alternativo y estado BLK. Ese puerto tiene el enlace físico activo, pero STP lo bloquea para evitar un bucle.

Después fijé las prioridades en las VLAN 10 y 99: 4096 en SW-CORE para que sea siempre el raíz, 8192 en SW-ACC como segundo, y SW-RED con la de por defecto.

![show spanning-tree vlan 10 en SW-CORE y SW-RED](capturas/05-stp-raiz.png)
*Después del cambio, SW-CORE es el raíz y Gi0/2 de SW-RED sigue como puerto alternativo bloqueado.*

Para probar la redundancia desactivé Gi0/1 de SW-CORE, el enlace directo con SW-ACC:

| Estado | Resultado | Camino y roles |
|---|---|---|
| Antes | Ping PC-TEC → PC-LAB correcto | SW-CORE (Gi0/1) → SW-ACC. Gi0/2 de SW-RED en Altn BLK |
| Enlace directo caído | Tras la convergencia, ping con 0 % de pérdida | SW-CORE (Gi0/2) → SW-RED → SW-ACC. Gi0/2 de SW-RED pasa a Desg FWD y Gi0/2 de SW-ACC a Root FWD |
| Enlace restaurado | Ping correcto | Vuelve el camino original y Gi0/2 de SW-RED vuelve a Altn BLK |

![Ping durante la caída del enlace directo](capturas/05-ping-redundancia.png)
*Con Gi0/1 de SW-CORE desactivado, el tráfico pasa por SW-RED y el ping sigue funcionando.*

Un puerto bloqueado por STP no es un puerto averiado: el enlace funciona y sigue recibiendo los mensajes de STP, pero no reenvía tráfico para evitar el bucle. En la prueba se ve: al caer el enlace directo, ese mismo puerto pasó a reenviar y la red siguió funcionando.

## Seguridad del puerto de PC-LAB

En Fa0/1 de SW-ACC, el puerto de PC-LAB, configuré la seguridad de puerto: una sola MAC permitida, aprendida automáticamente y guardada en la configuración (sticky). Si se conecta otra MAC, el switch descarta su tráfico y sube el contador de violaciones, pero no apaga el puerto (modo Restrict). Nada de esto se aplica a los trunks.

![show port-security en SW-ACC](capturas/05-port-security.png)
*Modo Restrict, puerto Secure-up, máximo 1 MAC, y la MAC de PC-LAB aprendida como SecureSticky.*

Esta medida no autentica a una persona: solo comprueba la MAC de la tarjeta de red, no quién usa el equipo, y una MAC se puede cambiar para copiar la de otro.

## Copia de la configuración

Activé el servicio TFTP en SRV-COPIES y exporté la configuración de SW-CORE como `SW-CORE-RA03.cfg`. La startup-config es una copia local: se conserva al reiniciar, pero si el switch se estropea se pierde con él. La copia en SRV-COPIES está en otro equipo, así que se puede recuperar aunque el switch falle o se cambie por otro.

Con `show version` vi el modelo (WS-C2960-24TT-L) y la versión de IOS (15.0(2)SE4). Antes de actualizar el IOS de un switch real comprobaría que la imagen nueva es compatible con el modelo y que hay espacio en la flash, y haría una copia de la configuración y del IOS actual en un servidor TFTP para poder volver atrás.
