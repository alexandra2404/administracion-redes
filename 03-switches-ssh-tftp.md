# 3. Tres switches con SSH y copias por TFTP

Ampliación de la oficina de NexaTech: tres switches Cisco 2960 en línea (`SW-OFICINA`, `SW-DISTRIBUCIO` y `SW-LABORATORI`), unidos por sus puertos GigabitEthernet, con todos los equipos y las interfaces de gestión en `192.168.76.0/24`. Sin VLAN nuevas ni router.

## Entorno

- Cisco Packet Tracer.
- Tres switches Cisco 2960, equipos de la oficina y un servidor TFTP.

En la topología puse notas junto a cada equipo con su nombre, función, IP y puerto:

![Topología con los tres switches, los PC y el servidor TFTP](capturas/03-topologia-tres-switches.png)

## Configuración básica de cada switch

```
hostname SW-OFICINA
enable secret <contraseña>
service password-encryption
interface vlan 1
 ip address 192.168.76.2 255.255.255.0
 no shutdown
```

La IP de gestión va en la interfaz virtual de la VLAN 1 (SVI), no en un puerto físico. Sirve para administrar el switch, no para enrutar.

![La interfaz Vlan1 con su IP de gestión y en estado up](capturas/03-svi-gestion.png)

`service password-encryption` solo oculta las contraseñas en la configuración (tipo 7), no es un cifrado fuerte. Por eso el acceso privilegiado va con `enable secret`, que sí guarda un hash.

## SSH en lugar de Telnet

```
ip domain-name <dominio>
username admin secret <contraseña>
crypto key generate rsa
ip ssh version 2
line vty 0 15
 login local
 transport input ssh
```

Con `transport input ssh` las líneas remotas solo aceptan SSH y Telnet queda bloqueado.

![Configuración de SSH y show ip ssh con la versión 2.0 activa](capturas/03-ssh-config.png)

Lo comprobé con `show ip ssh` y conectándome desde `PC-GESTIO` a dos switches, incluido el más alejado:

```
ssh -l admin 192.168.76.2
ssh -l admin 192.168.76.4
```

![Conexión por SSH desde PC-GESTIO a SW-OFICINA y SW-LABORATORI](capturas/03-ssh-prueba.png)

## Guardar y sacar copia de la configuración

```
copy running-config startup-config
copy running-config tftp:
```

La primera guarda los cambios para que no se pierdan al reiniciar. La segunda manda una copia al servidor TFTP (`SRV-COPIES`, `192.168.76.100`) con un nombre que identifica cada switch: `SW-OFICINA-backup.cfg`, etc.

![Copia de la configuración de SW-OFICINA al servidor TFTP](capturas/03-copia-tftp.png)

![Las tres copias guardadas en SRV-COPIES](capturas/03-tftp-ficheros.png)

## Tablas MAC y recorrido del ping

Después de hacer ping de un extremo a otro, `show mac address-table` en cada switch muestra por qué puerto ha aprendido cada equipo. En `SW-OFICINA`, por ejemplo, `PC-GESTIO` está en `Fa0/1` y el resto de equipos se aprenden por `Gig0/1`, el enlace hacia el switch central:

![Tabla MAC de SW-OFICINA](capturas/03-tabla-mac.png)

En el modo simulación se ve el Echo Request pasar por los tres switches y el Echo Reply volver por el mismo camino.

![Modo simulación siguiendo el ICMP por los switches](capturas/03-simulacion-icmp.png)

## Incidencia

`PC-GESTIO` no llegaba a `PC-TECNIC` aunque el enlace estaba en verde y el resto de la red funcionaba:

![Ping sin respuesta a PC-TECNIC](capturas/03-incidencia-ping.png)

Descarté el cable y con `ipconfig` en `PC-TECNIC` vi que tenía `192.168.99.20` en lugar de `192.168.76.20`: estaba en otra red y, sin router, no podía hablar con los demás.

![ipconfig en PC-TECNIC con la IP de otra red](capturas/03-incidencia-ipconfig.png)

Corregí la IP y repetí el ping, esta vez con respuesta:

![Ping correcto después de corregir la IP](capturas/03-incidencia-resuelta.png)
