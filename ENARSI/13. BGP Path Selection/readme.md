## Conceptos Generales:

### Mejor ruta elegido por BGP:
BGP automáticamente instala la primera ruta y lo pone como mejor ruta. Cuando se recibe adicionales, se compara con 13 indicadores posibles.

- Weight / MAYOR ++ (CISCO)
- Local Preference / MAYOR ++
- Originated por el router local.
- AIGP (Accumulated Interior Gateway Protocol) / CORTO --
- AS_Path / CORTO --
- Origin Code / MEJOR
- MED (Multi-exit discriminator) / MENOR --
- Preferencia por ruta EXTERNO que por ruta INTERNO
- Preferencia por ruta a través el MÁS CERCANO IGP Neighbor
- Preferencia por ruta de la sesión MAS VIEJA eBGP
- Preferencia por ruta con el MENOR BGP ROD Neighbor
- Preferencia por ruta con el MÍNIMO LONGITUD de LISTA Cluster
- Preferencia por ruta cib el MENOR IP Address Neighbor

### Saber porque BGP elije esa ruta:
Comando `show bgp afi safi [bestpath | best-path-reason]`

### ECMP BGP Multirutas:
BGP permite instalar muchas rutas usando multipath. Esta tiene 3 variantes.

1. eBGP multipath
2. iBGP multipath
3. eBGP y iBGP (eiBGP) multipath

Habilitar multipath no afecta a los vecinos, solo se seguirá anunciando la mejor ruta hacia los PEER. Cuando es configurado las rutas adicionales necesitan igualar las siguientes PA:

- Weight
- Local Preference
- AS_Path length
- AS_Path content (a pesar que confederaciones pueden contener ruta AS_CONFED_S)
- Origen
- MED
- Método de anuncio (iBGP o eBGP) (Si es por iBGP el coste de IGP debe ser igual y eBGP debe ser considerado igual)

- eBGP multipath se configura `maximum-paths number-paths`

- iBGP multipath se configura `maximum-paths ibgp number-paths`

## Elección de preferencia:

### WEIGHT (CISCO)
````
ip prefix-list PRE172 permit 172.16.0.0/24
!
route-map AS200 permit 10
 match ip address prefix-list PRE172
 set weight 222 ------
route-map AS200 permit 20
!
router bgp 400
 neighbor 10.24.1.2 remote-as 200
 neighbor 10.24.1.2 route-map AS200 in ------
 neighbor 192.168.5.5 remote-as 400
 neighbor 192.168.5.5 update-source Loopback0
 neighbor 192.168.5.5 next-hop-self ------
 neighbor 192.168.6.6 remote-as 400
 neighbor 192.168.6.6 update-source Loopback0
 neighbor 192.168.6.6 next-hop-self
````

 WEIGHT Peer-Group:
````
ip prefix-list PRE172 permit 172.24.0.0/24
!
route-map AS300 permit 10
 match ip address prefix-list PRE172
 set weight 333 ------
route-map AS300 permit 20
!
router bgp 400
 no bgp default ipv4-unicast
 neighbor AS400 peer-group ------
 neighbor AS400 update-souce Loopback0
 neighbor 10.36.1.3 remote-as 300
 neighbor 192.168.4.4 peer-group AS400
 neighbor 192.168.5.5 peer-group AS400
 !
 address-family ipv4
  neighbor AS400 next-hop-self
  neighbor 10.36.1.3 activate
  neighbor 10.36.1.3 route-map AS300 in ------
  neighbor 192.168.4.4 activate
  neighbor 192.168.5.5 activate
````
- Los cambios de WEIGHT son solo LOCALES---

### LOCAL_PREF (Well-Known discretionary PA) 0 - 4,294,967,295
````
ip prefix-list PRE172 permit 172.16.0.0/24
!
route-map AS200 permit 10
 match ip address prefix-list PRE172
 set local-preference 222 ------
route-map AS200 permit 20
!
router bgp 400
 neighbor 10.24.1.2 remote-as 200
 neighbor 10.24.1.2 route-map AS200 in ------
 neighbor 192.168.5.5 remote-as 400
 neighbor 192.168.5.5 update-source Loopback0
 neighbor 192.168.5.5 next-hop-self
 neighbor 192.168.6.6 remote-as 400
 neighbor 192.168.6.6 update-source Loopback0
 neighbor 192.168.6.6 next-hop-self
````
- Default de LOCAL_PREF es 100 y es posible anunciar para otros prefijos a los iBGP routers.

### Localmente Originado.
Orden de preferencia:
1. Rutas anunciadas localmente
2. Redes que fueron agregadas localmente
3. Rutas recibidas por BGP Peers

### AIGP:
Es OPCIONAL y NO-TRANSITIVO. Los vecinos deben tener activado el AIGP, las métricas por vecino bgp se activa con `neighbor ip-address aigp` y puede ser usados por Route-maps con `set aigp.metric {igp-metric | metric}`

- Una ruta con métricas AIGP es PREFERIDA a una que no tenga

### AS_Path CORTO:
La ruta con el AS_PATH mas corto es preferido.
- En caso de confederación (AS_CONFED_SEQUENCE) no es contado.
- Para direcciones AGGREGATED con múltiples ASNs dentro dela porición AS_SET de AS_PATH, el AS_SET cuanto como UNO entry AS_PATH.

Hace una AS_PATH más largo es con el comando `set as_path prepend as-number` dentro de un Route-Map.

````
ip prefix-list PRE172 permit 172.24.0.0/24
!
route-map AS200 permit 10
 match ip address prefix-list PRE172
 set as-path prepend 222 210 ------
route-map AS200 permit 20
!
router bgp 400
 neighbor 10.24.1.2 remote-as 200
 neighbor 10.24.1.2 route-map AS200 in ------
````

### Tipo de Origen:
Este es de tipo *well-known Mandatory BGP PA*

- Network Sentence estan como i (IGP)
- Redistribuidos esta como ? (imcomplete)

El orden de preferencia es:
1. IGP origen
2. Exterior Gateway Protocol (EGP)
3. Origen Imcompleto.

Es posible modificar el origen con route map:
- `set origin {igp | imcomplete}`

El origen EGP no puede configurado manualmente en routers IOS XE.

````
ip prefix-list PRE172 permit 172.24.0.0/24
!
route-map AS200 permit 10
 match ip address prefix-list PRE172
 set origin incomplete ------
route-map AS200 permit 20
!
router bgp 400
 neighbor 10.24.1.2 remote-as 200
 neighbor 10.24.1.2 route-map AS200 in ------
````

### Multi-Exit Discriminator:
Factor *no-transitivo* de un valor 32 bita 0 - 4,294,967,295.
El valor default de MED es la *métrica de ruta de IGP*. Si el MED es recibido de una sesión eBGP, este puede ser anunciado a otros pares iBGP, pero no debe ser enviado AFUERA del AS del que fue recibido.

Puede ser modificado con Route-Map `set metric metric`

````
ip prefix-list PRE172-01 permit 172.16.0.0/24
ip prefix-list PRE172-02 permit 172.20.0.0/24
ip prefix-list PRE172-03 permit 172.24.0.0/24
!
route-map AS200-R2 permit 10
 match ip address prefix-list PRE172-01
 set metric 40 ------
route-map AS200-R2 permit 20
 match ip address prefix-list PRE172-02
 set metric 50
route-map AS200-R2 permit 30
 match ip address prefix-list PRE172-03
 set metric 90
route-map AS200-R2 permit 40
!
router bgp 400
 neighbor 10.24.1.2 remote-as 200
 neighbor 10.24.1.2 route-map AS200-R2 in ------
````
- Es preferido una ruta con *MED PERDIDO* sobre una ruta que tenga MED. Puede ser modifica y por una organización y preferir la ruta que no tenga MED con el comando.
````
bgp bestpath med missing-as-worst
````

> [!NOTE]
> El comando `default-metric metric` configura la métrica hacia un valor específico cuando una ruta es recibido sin MED.

- Condición de siempre comparar MED.

La comparación DEFAULT para MED requiere que los AS_PATHs sean idénticos, debido a que, las políticas que se usa para medir MED varia entre ASs.

Estos comandos son necesarios para la comparación de MED.
````
bgp always-compare-med
````

### eBGP sobre iBGP:
El orden de desición es el siguiente:
1. eBGP peer
2. Miembro de Confederación AS (Confederación está fuera de ENARSI)
3. iBGP peer

### Métrica IGP más baja:
Siguiente decisión se usa con el costo de IGP más bajo.

### Sesión EBGP más viejo:
Basado en la sesión (ESTABLISHED) más vieja

### Router-ID:
El siguiente paso es buscar el ROUTER más BAJO.

### Cluster List Lenght Mínimo.
El siguiente es bucar el *cluster list lenght*. Es *no transitivo* que es adjuntado mas NO SOBREESCRITO.

Router reflectors usando el `cluster-id` como atributo de prevención de Loops. Es localmente generado y en términos simples esto localiza la ruta que viajo el menor numero de saltos en anuncios iBGP.

### El menor dirección de Vecino.

Como último paso. Este paso está limitado a peer iBGP porque los peer eBGP usan las rutas más viejas como desempate.

##