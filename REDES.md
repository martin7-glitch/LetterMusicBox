# REDES.md — ExpoTécnica 2026
## Grupo 2: Duarte – Jabornisky – Romero L.
### Proyecto: LetterMusicBox — Catálogo musical

## 1. Descripción de la organización y escenario

Se propone implementar LetterMusicBox en una **biblioteca y centro de catalogación musical**. El personal utiliza computadoras cableadas para registrar, consultar, editar y organizar canciones. Los visitantes pueden conectarse a una red Wi-Fi independiente, pero no deben acceder a los servidores internos.

La infraestructura separa los servidores, los puestos de trabajo y los invitados mediante VLAN. La salida a Internet se realiza a través de un router.

**Arquitectura prevista:** un servidor de aplicación (HTTP y DNS) y un servidor de base de datos MongoDB. El servidor de aplicación recibe las solicitudes de los usuarios y se comunica con MongoDB; los equipos de usuarios no acceden directamente a la base de datos.

> **Observación importante sobre el código actual:** el archivo compartido de LetterMusicBox utiliza Python/Tkinter y se conecta a `mongodb://localhost:27017/`. Eso corresponde a una aplicación de escritorio con MongoDB local, no a una aplicación web cliente-servidor. Para cumplir literalmente el escenario HTTP/DNS de esta consigna, la aplicación deberá adaptarse para ejecutarse como servicio web en el servidor de aplicación (por ejemplo, con Flask) y conectarse a MongoDB por la IP privada del servidor de base de datos. El diseño de red de este documento representa esa arquitectura objetivo; no afirma que el código actual ya funcione de esa manera.

## 2. Topología propuesta

La topología utiliza:
- 1 router Cisco 2911 (o equivalente), con una interfaz LAN troncal y una interfaz WAN hacia Internet.
- 1 switch Cisco 2960 (o equivalente).
- 1 punto de acceso inalámbrico conectado a un puerto de acceso de la VLAN 30.
- 1 servidor de aplicación con HTTP y DNS.
- 1 servidor MongoDB.
- 4 PC cableadas de empleados.
- Dispositivos inalámbricos de invitados.

El enlace entre el router y el switch es **TRUNK 802.1Q**. El router realiza el enrutamiento entre VLAN mediante subinterfaces (Router-on-a-Stick).

### Distribución de puertos del switch

| Puerto del switch | Conexión | Modo | VLAN |
|---|---|---|---|
| Fa0/1 | Servidor de aplicación | ACCESS | 10 |
| Fa0/2 | Servidor MongoDB | ACCESS | 10 |
| Fa0/3 | PC-Usuario-1 | ACCESS | 20 |
| Fa0/4 | PC-Usuario-2 | ACCESS | 20 |
| Fa0/5 | PC-Usuario-3 | ACCESS | 20 |
| Fa0/6 | PC-Usuario-4 | ACCESS | 20 |
| Fa0/7 | Punto de acceso Wi-Fi (SSID Invitados) | ACCESS | 30 |
| Gi0/1 | Router G0/0 | TRUNK | 10, 20, 30 |

Si el modelo de switch elegido no dispone de Gi0/1, utilizar otro puerto Gigabit disponible y adaptar el comando de configuración.

## 3. Segmentación mediante VLAN

| VLAN ID | Nombre | Uso | Dispositivos |
|---:|---|---|---|
| 10 | SERVIDORES | Servicios internos | Servidor de aplicación y servidor MongoDB |
| 20 | USUARIOS | Personal de la biblioteca | 4 o más PC cableadas |
| 30 | INVITADOS | Visitantes | Clientes Wi-Fi mediante el punto de acceso |

La separación reduce el tráfico innecesario y permite aplicar reglas de acceso diferentes para cada sector.

## 4. Plan de direccionamiento IP — VLSM

Bloque asignado al Grupo 2: **192.168.2.0/24**.

Se reserva una subred para cada VLAN. Las subredes no se superponen y pertenecen al bloque asignado.

| VLAN | Red / Prefijo | Máscara | Rango de hosts utilizables | Gateway | Broadcast | Hosts útiles |
|---|---|---|---|---|---|---:|
| 10 – SERVIDORES | 192.168.2.0/28 | 255.255.255.240 | 192.168.2.1 – 192.168.2.14 | 192.168.2.1 | 192.168.2.15 | 14 |
| 20 – USUARIOS | 192.168.2.32/27 | 255.255.255.224 | 192.168.2.33 – 192.168.2.62 | 192.168.2.33 | 192.168.2.63 | 30 |
| 30 – INVITADOS | 192.168.2.64/27 | 255.255.255.224 | 192.168.2.65 – 192.168.2.94 | 192.168.2.65 | 192.168.2.95 | 30 |

Se eligió `/28` para servidores porque se necesitan pocas direcciones fijas, y `/27` para usuarios e invitados para disponer de más direcciones dinámicas. Los bloques están alineados con sus tamaños y no se solapan. El espacio restante del `/24` queda reservado para futuras ampliaciones.

### Direcciones fijas de infraestructura

| Dispositivo | VLAN | Dirección IP | Máscara | Gateway |
|---|---:|---|---|---|
| Router — subinterfaz VLAN 10 | 10 | 192.168.2.1 | 255.255.255.240 | — |
| Servidor de aplicación (HTTP + DNS) | 10 | 192.168.2.2 | 255.255.255.240 | 192.168.2.1 |
| Servidor MongoDB | 10 | 192.168.2.3 | 255.255.255.240 | 192.168.2.1 |
| Router — subinterfaz VLAN 20 | 20 | 192.168.2.33 | 255.255.255.224 | — |
| Router — subinterfaz VLAN 30 | 30 | 192.168.2.65 | 255.255.255.224 | — |

### Asignación dinámica DHCP

| VLAN | Dirección excluida/reservada | Rango DHCP propuesto |
|---|---|---|
| 20 – USUARIOS | 192.168.2.33 (gateway) | 192.168.2.34 – 192.168.2.62 |
| 30 – INVITADOS | 192.168.2.65 (gateway) | 192.168.2.66 – 192.168.2.94 |

Los servidores usan IP fija. Los equipos de usuarios e invitados reciben automáticamente su configuración IP mediante DHCP.

## 5. Servicios de red

- **DHCP:** servicio en el router para las VLAN 20 y 30.
- **DNS:** servicio en el servidor de aplicación `192.168.2.2`. Crear un registro A: `app.expotecnica.local` → `192.168.2.2`.
- **HTTP:** servicio en el servidor de aplicación. Para la simulación se utiliza HTTP por TCP/80. Si la aplicación web se implementa con Flask en TCP/5000, se debe cambiar el puerto permitido en la ACL y documentarlo.
- **MongoDB:** servidor independiente con IP `192.168.2.3`; puerto TCP/27017.

## 6. Seguridad y reglas de acceso (ACL)

Política propuesta:
1. La VLAN 30 (INVITADOS) no puede acceder a la subred de servidores `192.168.2.0/28`.
2. La VLAN 20 (USUARIOS) puede consultar DNS y acceder al servidor de aplicación por HTTP (TCP/80), pero no puede acceder directamente al servidor MongoDB ni a otros servicios internos.
3. MongoDB (TCP/27017) debe aceptar conexiones únicamente desde el servidor de aplicación `192.168.2.2`.
4. El acceso administrativo a los equipos de red se realiza mediante SSH, no Telnet.

**Aclaración técnica:** las ACL de capa 3 del router no inspeccionan el tráfico que circula directamente entre dos equipos de la misma VLAN, porque ese tráfico se conmuta dentro del switch. Por eso, además de las ACL del router, la restricción de MongoDB debe configurarse en el firewall del propio servidor de base de datos: permitir TCP/27017 desde `192.168.2.2` y denegar ese puerto desde cualquier otro origen.

## 7. Configuración de referencia para Cisco Packet Tracer

Los siguientes fragmentos son una guía inicial. Los nombres de interfaces pueden variar según el modelo seleccionado. Reemplazar las contraseñas de ejemplo por claves de práctica acordadas con el docente; no publicar contraseñas reales en GitHub.

### 7.1 Switch: VLAN, puertos de acceso y troncal

```text
enable
configure terminal
hostname SW-LETTERMUSICBOX
no ip domain-lookup

vlan 10
 name SERVIDORES
vlan 20
 name USUARIOS
vlan 30
 name INVITADOS

interface fa0/1
 description SERVIDOR-APLICACION
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast

interface fa0/2
 description SERVIDOR-MONGODB
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast

interface range fa0/3-6
 description PCS-USUARIOS
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast

interface fa0/7
 description ACCESS-POINT-INVITADOS
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast

interface gi0/1
 description TRUNK-HACIA-ROUTER
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30

end
write memory
```

### 7.2 Router: subinterfaces y gateways (Router-on-a-Stick)

```text
enable
configure terminal
hostname R-LETTERMUSICBOX
no ip domain-lookup

interface g0/0
 no shutdown

interface g0/0.10
 encapsulation dot1Q 10
 ip address 192.168.2.1 255.255.255.240

interface g0/0.20
 encapsulation dot1Q 20
 ip address 192.168.2.33 255.255.255.224

interface g0/0.30
 encapsulation dot1Q 30
 ip address 192.168.2.65 255.255.255.224
```

### 7.3 Router: DHCP para usuarios e invitados

```text
ip dhcp excluded-address 192.168.2.33
ip dhcp excluded-address 192.168.2.65

ip dhcp pool VLAN20-USUARIOS
 network 192.168.2.32 255.255.255.224
 default-router 192.168.2.33
 dns-server 192.168.2.2
 domain-name expotecnica.local

ip dhcp pool VLAN30-INVITADOS
 network 192.168.2.64 255.255.255.224
 default-router 192.168.2.65
 ! DNS publico para invitados: requiere salida a Internet configurada
 dns-server 1.1.1.1
```

### 7.4 Router: ACL para usuarios e invitados

```text
ip access-list extended ACL-USUARIOS-IN
 permit udp any eq 68 any eq 67
 permit udp 192.168.2.32 0.0.0.31 host 192.168.2.2 eq 53
 permit tcp 192.168.2.32 0.0.0.31 host 192.168.2.2 eq 53
 permit tcp 192.168.2.32 0.0.0.31 host 192.168.2.2 eq 80
 deny ip 192.168.2.32 0.0.0.31 192.168.2.0 0.0.0.15
 permit ip 192.168.2.32 0.0.0.31 any

interface g0/0.20
 ip access-group ACL-USUARIOS-IN in

ip access-list extended ACL-INVITADOS-IN
 permit udp any eq 68 any eq 67
 deny ip 192.168.2.64 0.0.0.31 192.168.2.0 0.0.0.15
 permit ip 192.168.2.64 0.0.0.31 any

interface g0/0.30
 ip access-group ACL-INVITADOS-IN in
```

La primera ACL permite DHCP, DNS y acceso al servidor web, bloquea el resto del acceso a la VLAN de servidores y permite otros destinos (por ejemplo, Internet, si se configura la salida). La segunda permite DHCP y bloquea el acceso de invitados a toda la subred de servidores. Para invitados se propone DNS público; la salida a Internet y NAT/PAT deben configurarse si se desea que esa resolución funcione.

> DHCP utiliza tráfico de difusión antes de que el cliente tenga una IP. Si la simulación muestra problemas al entregar direcciones, revisar el comportamiento de DHCP y la ACL en el modelo de router utilizado; no agregar reglas a ciegas.

### 7.5 Router: acceso administrativo por SSH

```text
configure terminal
ip domain-name expotecnica.local
username admin privilege 15 secret CAMBIAR_POR_CLAVE_DE_PRACTICA
enable secret CAMBIAR_POR_CLAVE_DE_PRACTICA
service password-encryption
crypto key generate rsa
! Elegir 1024 o 2048 bits si el modelo lo permite
ip ssh version 2

line vty 0 4
 login local
 transport input ssh
 exec-timeout 5 0

banner motd #ACCESO SOLO PARA PERSONAL AUTORIZADO#
end
write memory
```

### 7.6 Servicios en los servidores

**Servidor de aplicación — 192.168.2.2**
- IP fija: `192.168.2.2/28`.
- Gateway: `192.168.2.1`.
- Activar HTTP.
- Activar DNS y crear el registro A `app.expotecnica.local` con dirección `192.168.2.2`.

**Servidor MongoDB — 192.168.2.3**
- IP fija: `192.168.2.3/28`.
- Gateway: `192.168.2.1`.
- En una implementación real, configurar el firewall para permitir TCP/27017 solamente desde `192.168.2.2`.
- Configurar la aplicación para conectarse a MongoDB usando la dirección privada del servidor de base de datos, no `localhost`.

## 8. Pruebas de verificación que deben realizarse

Completar esta tabla con los resultados reales y adjuntar capturas de Packet Tracer. No marcar una prueba como exitosa hasta haberla ejecutado.

| N.º | Prueba | Resultado esperado | Resultado real |
|---:|---|---|---|
| 1 | PC de VLAN 20 obtiene IP por DHCP | IP 192.168.2.34–62 y gateway 192.168.2.33 | Pendiente |
| 2 | Cliente Wi-Fi de VLAN 30 obtiene IP por DHCP | IP 192.168.2.66–94 y gateway 192.168.2.65 | Pendiente |
| 3 | PC de usuarios consulta `app.expotecnica.local` | Resuelve a 192.168.2.2 | Pendiente |
| 4 | PC de usuarios accede al HTTP del servidor de aplicación | Permitido | Pendiente |
| 5 | PC de usuarios intenta acceder directamente a MongoDB | Bloqueado por política | Pendiente |
| 6 | Cliente invitado intenta llegar a 192.168.2.2 o 192.168.2.3 | Bloqueado | Pendiente |
| 7 | Servidor de aplicación accede a MongoDB por TCP/27017 | Permitido | Pendiente |
| 8 | Acceso administrativo al router por SSH | Permitido; Telnet no permitido | Pendiente |

Comandos útiles:
```text
show vlan brief
show interfaces trunk
show ip interface brief
show ip dhcp binding
show access-lists
show ip route
```

En las PC se pueden utilizar `ipconfig`, `ping` y `tracert`. Para probar HTTP, abrir el navegador de la PC e ingresar `http://app.expotecnica.local`.

## 9. Bitácora de resolución de problemas

Completar con al menos dos inconvenientes que realmente hayan ocurrido durante el armado. Los siguientes son ejemplos posibles, no fallas que afirmemos haber experimentado.

| Problema observado | Causa posible | Solución aplicada |
|---|---|---|
| Una PC no recibe dirección DHCP | Puerto asignado a una VLAN incorrecta o pool DHCP mal configurado | Revisar VLAN del puerto, gateway y configuración del pool |
| No se puede acceder al servidor desde otra VLAN | Subinterfaz, encapsulación 802.1Q o gateway incorrecto | Revisar trunk, subinterfaces y direccionamiento |

## 10. Integración Redes + Seguridad

Completar la columna de amenaza con las amenazas identificadas en el archivo `SECURITY.md` del proyecto. Como ese archivo no fue incluido en el material recibido, los siguientes son ejemplos de relación que deben contrastarse con dicho documento.

| Medida de red | Amenaza que ayuda a mitigar | Cómo se verificará |
|---|---|---|
| VLAN 30 separada y ACL que bloquea Invitados → Servidores | Acceso no autorizado desde la red de invitados | Intentar ping o acceso al servidor desde un cliente invitado: debe fallar |
| ACL de VLAN 20 que permite HTTP y DNS al servidor de aplicación, pero bloquea otros accesos a servidores | Acceso directo de usuarios a servicios internos no necesarios | Probar HTTP permitido y acceso directo a MongoDB bloqueado |
| Firewall del servidor MongoDB limitado al servidor de aplicación | Acceso no autorizado a la base de datos | Probar conexión al puerto 27017 desde el servidor de aplicación y desde una PC de usuario |
| SSH y Telnet deshabilitado | Administración remota insegura | Verificar que SSH funcione y Telnet no esté habilitado |

## 11. Demostración en vivo para la ExpoTécnica

Durante la exposición se propone mostrar:
1. La topología completa y las tres VLAN.
2. Una PC de usuarios obteniendo una IP automáticamente por DHCP.
3. La resolución DNS de `app.expotecnica.local` y el acceso HTTP al servidor de aplicación.
4. Un intento desde un dispositivo invitado hacia la VLAN de servidores que resulte bloqueado por la ACL.
5. La política que permite al servidor de aplicación comunicarse con MongoDB.

## 12. Conclusión

La propuesta organiza la red de LetterMusicBox en tres segmentos diferenciados: servidores, usuarios e invitados. El direccionamiento utiliza el bloque `192.168.2.0/24` asignado al Grupo 2 y subredes VLSM sin superposición. La combinación de VLAN, DHCP, DNS, HTTP, ACL y acceso administrativo por SSH permite construir una infraestructura ordenada y aplicar controles de acceso acordes al escenario.

La simulación y las capturas deben completarse en Cisco Packet Tracer antes de considerar finalizada la entrega.
