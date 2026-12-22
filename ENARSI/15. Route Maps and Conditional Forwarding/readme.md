## Conceptos Generales:
### ACLs:
- Estandar (1-99) (1300-1999) o nombrado.

La configuración de estándar se mantiene igual.

- Extendido (100-199) (2000-2699) o nombrado
````
permit protocol souce source wildcard destination destination-wildcard
````
Ejemplos:
ACL-Ext|Las redes que encaja
:---|:---
permit ip 10.0.0.0 0.0.0.0 255.255.0.0 0.0.0.0|Permite solo la red 10.0.0.0/16
permit ip 10.0.0.0 0.0.255.0 255.255.255.0 0.0.0.0|Permite cualquier red 10.0.x.0 con un prefijo de máscara /24
permit ip 172.16.0.0 0.0.255.255 255.255.255.0 0.0.0.255|Permite cualquier red 172.16.x.x con una longitud de máscara de /24 a /32
permit ip 172.16.0.0 0.0.255.255 255.255.255.128 0.0.0.127|Permite cualquier red 172.16.x.x con una longitud de máscara de /25 a /32

### Prefix Match:
Un prefix match contiene 2 partes: Un (Patrón de BIT de Alto Orden) y (Contador de BIT de Alto Orden).

Algunos refieren a (Patrón de BIT de Alto Orden) como la Address o Network y a (Contador de BIT de Alto Orden) como la longitud o longitud de la máscara.

Ejemplo:

10.168.0.0/13 ge 24, se tiene a los prefijos de ejemplo:

10.168.0.0/13  NO -> **00001010 10101** 000 00000000 | 00000000 13 
- Máscara muy corta

10.168.0.0/24  SI -> **00001010 10101** 000 00000000 | 00000000 24 
- Máscara dentro de mayor e igual a 24

10.173.1.0/28  SI -> **00001010 10101** 101 00000000 | 00000000 28 
- Máscara dentro de mayor e igual a 24

10.104.0.0/24  NO -> **00001010 01101** 000 00000000 | 00000000 24 
- Los primeros 13 bits no cumplen

### Listas Prefix
Una Lista de Prefix puede contener vatios *prefix match*

Ejemplo:
````
ip prefix-list RFC1918 seq 5 permit 192.168.0.0/16 ge 32
ip prefix-list RFC1918 seq 10 deny 0.0.0.0/0 ge 32
ip prefix-list RFC1918 seq 15 permit 10.0.0.0/8 le 32
ip prefix-list RFC1918 seq 20 permit 172.16.0.0/12 le 32
ip prefix-list RFC1918 seq 25 permit 192.168.0.0/16 le 32
````

También para ipv6:
````
ipv6 prefix-list PRIVATE-IPV6 seq 5 permit 2001:2::/48 le 128
ipv6 prefix-list PRIVATE-IPV6 seq 10 permit 2001:db8::/32 le 128
````

### Route-Map:
Acá encaja todo y se usa todo lo anterior:
````
! Prefixes that match ACL-ONE are permitted. Route-map completes processing upon a match

route-map EXAMPLE deny 20
 match ip address ACL-TWO
! Prefixes that match ACL-TWO are denied. Route-map completes processing upon a match

route-map EXAMPLE permit 30
 match ip address ACL-THREE
 set metric 20
! Prefixes that match ACL-THREE are permitted and modify the metric. Route-map completes
! processing upon a match

route-map EXAMPLE permit 40
! Because a matching criteria was not specified, all other prefixes are permitted
! If this sequence was not configured, all other prefixes would drop because of the
! implicit deny  for all route-maps
````

### Condicionales dentro del Route-Map:
````
- match as-path acl-number (ACL con REGEX para as-path)
- match community comminity-list
- match interface interface-id
- match ip address {acl-number or name}
- match local-preference
- match metric {1 - 4294967295 | external 1 - 4294967295}[+- deviation]
- match source-protocol {bgp asn | connected | eigrp asn | ospf process-id | static}
- match tag tag-value
````
- Condiciones múltiples de coincidencias.

Es posible tener varias ACL, listas prefijo, tags y etc que pueden ser configuraras en una secuencia de route-map. **Solo UNA variables debe encajar para calificar a la condición. SIEMPRE EN CUANDO SEA DEL MISMO TIPO (ACL-ACL,PREFIX-PREFIX)**. *Se usa el operador Lógico OR para la configuración.* Recordad el deny implícito.

Si hay diferentes condiciones que deben coincidir en una secuencia de route-map (ejem: ACL-METRIC). *Se usa el operador Lógico AND para la configuración.*

- Coincidencias complejas:

Hay casos donde el ACL o ACL_Path se encontrará un DENY.

Coincidir un DENY en el criterio general EXCLUYE a la ruta de esa secuencia de ROUTE-MAP.

EJEMPLO:
````
ip access-list standard ACL-ONE
 deny   172.16.1.0 0.0.0.255
 permit 172.16.0.0 0.0.255.255

route-map EXAMPLE permit 10
 match ip address ACL-ONE
!
route-map EXAMPLE deny 20
 match ip address ACL-ONE
!
route-map EXAMPLE permit 30
 set metric 20
````
el 172.16.1.0 0.0.0.255 pasa de largo hasta la 30 porque en el 10 y 20 es negado por el ACL

### Acciones OPCIONALES:
Lo siguiente se puede hacer con router map.
````
- set as-path prepend {as-number-pattern | last-as 1-10}
- set ip next-hop {ip-address | peer-address | self}
- set local-preference 0-4294967295
- set metric {+value | value | value (0-4294967295)} 
- set origin {igp | incomplete}
- set tag tag-value (0-4294967295)
- set weight 0-65535
````
### Continuar.
Hay un comando que se pone en los route-map que es **continue** en caso quisieras que continue el route map con la siguiente secuencia, pero no es recomendado. Porque genera problemas de troubleshooting

### Reénvío condicional:
El famoso PBR (Policy-based-routing), permite envío condicional con lo siguiente:
- Routing por tipo de protocolo (ICMP, TCP, UDP etc.)
- Routing por ORIGEN, DESTINO dirección IP o ambos.
- Asignación manual de diferentes rutas de red hacia mismo destino, basado en tolerancia a latencia, velocidad del link o utilización de tráfico transitorio.

Contras:
- Complejidad de escalabilidad.
- No tiene inteligencia de red
- Complejidad en solucionar.

> [!IMPORTANT]
> PBR no modifica la RIB, políticas no son universales para todos los paquetes.

Ejemplo
````
R2
ip access-list extended ACL-PBR
 permit ip 10.1.1.0 0.0.0.255 10.5.5.0 0.0.0.255
!
route-map PBR-TRANSIT permit 10
 match ip address ACL-PBR
 set ip next-hop 10.23.1.3 ------
!
interface GigabitEthernet0/1
 ip address 10.12.1.2 255.255.255.0
 ip policy route-map PBR-TRANSIT ------
````
Esto es para tráfico NO generado LOCALMENTE

### Reénvío condicional LOCAL:
- Para tráfico LOCAL se tiene `ip local policy route-map-name`
````
R1
ip access-list extended ACL-MANAGEMENT-LOCAL-PBR
 permit permit ip 172.16.14.0 0.0.0.255 any
!
route-map LOCAL-PBR permit 10
 match ip address ACL-LOCAL-PBR
 set ip next-hop 172.16.14.4 ----
!
ip local policy route-map LOCAL-PBR ----
````
Debug clásico `debug ip policy`

## TroubleShooting:
- debug ip policy
- show route-map
- show ip policy
````
Cambiar Route-map
config t
Enter configuration commands, one per line. End with CNTL/Z.
Branch(config)# route-map PBR_EXAMPLE permit 10
Branch(config-route-map)# no set ip default next-hop 10.1.14.1
Branch(config-route-map)# set ip next-hop 10.1.14.1
Branch(config-route-map)# end
---------------------------
Cambiar de DENY a PERMIT route map
Branch(config)# route-map PBR_EXAMPLE permit 10
Branch(config-route-map)# end
---------------------------
Verificar que esté en la interfaz correcta
````