## Conceptos Generales:
### Sumarización de prefijos:
Sumarizar rutas disminuye la carga del equipo de red. Además que el equipo origen configura un NEXT-HOP hacia NULL0 como prevención de loops.
````
aggregate-address network subnet-mask [summary-only] [as-set]
````
Sin AFI
````
R1# show running-config | section router bgp
router bgp 65100
 bgp log-neighbor-changes
 aggregate-address 172.16.0.0 255.255.240.0 summary-only ------
 redistribute connected
 neighbor 10.12.1.2 remote-as 65200
````
- Si solo pones el aggregate sin summary-only aparecen los prefijos sumarizados también. Así que si quieres que solo apareza la ruta sumarizada en los otros routers se debe de usar el `summary-only`.

### Atomic-Atribute:
Cuando sumarizas las rutas en BGP con un prefijo más corto, no se anuncia por defecto el AS_PATH desde antea que la ruta fue sumarizada. Otros atributos como Multi Exit Discriminator (MED) y comunidades BGP no son uncluidos en el prefijo agregado. 

El atributo `atomic aggregate` indica que una perdida de información ocurrió

### AS-SET:
Para mantener la información de las rutas BGP, la opción `as-set` debe ser usada con el comando `aggregate-address`, los componentes y la información son copiados sobre ello. La configuraciones del `AS-Path` de los prefijos originales son almacenados en la porción en el `AS-SET`

Con AFI
````
router bgp 65200
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 neighbor 10.12.1.1 remote-as 65100
 neighbor 10.23.1.3 remote-as 65300
 !
address-family ipv4
  aggregate-address 192.168.0.0 255.255.0.0 as-set summary-only ------
  aggregate-address 172.16.0.0 255.255.240.0 as-set summary-only
  redistribute connected
  neighbor 10.12.1.1 activate
  neighbor 10.12.1.3 activate
````

## Manipulación de Rutas y Filtro de las mismas:
La selección de rutas condicionales es un método para la seleccionar que cosa anunciar o recibir.

Flujo de ingreso de rutas:

Rutas-ingresadas-peer -> Adj-RIB-In -> Políticas-Inbound-Route -> Loc-Rib(BGP Database) -> Next-Hop-Validation -> Identifica-mejor-ruta-BGP -> Instala-Rutas-en-RIB-Global

Flujo de rutas declaradas, agregadas o network:

Sentencia-Network -> Chequeo-existencia-RIB -> Loc-Rib(BGP Database) -> Next-Hop-Validation -> Identifica-mejor-ruta-BGP -> Políticas-Route-Outbound -> Adj-RIB-Out -> Rutas-hacia-Peer-Destino

### Distribute-list:
Filtros basados en Extended o Standard (ACL). Denegar Implícitamente

Config:
````
ip access-list extended ACL-ALLOW
 permit ip 192.168.0.0 0.0.255.255 host 255.255.255.255
 permit ip 100.64.0.0 0.0.255.0 host 255.255.255.128
!
router bgp 65100
 neighbor 10.12.1.2 remote-as 65200
 address-family ipv4
 neighbor 10.12.1.2 distribute-list ACL-ALLOW in
````
Primero permite de 192.168.0.0 a 192.168.255.255 con una máscara /32, el segundo permite 100.64.x.0 con máscara /25

### Prefix-list:
Filtro basado en prefijos. Denegar Implícitamente

Config
````
ip prefix-list RFC1918 seq 10 permit 10.0.0.0/8 le 32
ip prefix-list RFC1918 seq 20 permit 172.16.0.0/12 le 32
ip prefix-list RFC1918 seq 30 permit 192.168.0.0/16 le 32
router bgp 65100
address-family ipv4 unicast
 neighbor 10.12.1.2 prefix-list RFC1918 in
````

### AS_Path ACL/Filtering:
Lista de comandos REGEX que pueden ser usados para permitir o negar un prefijo de red. Denegar Implícitamente

- Perfecto para AS_PATH

Config AS_Path ACL
````
ip as-path access-list 1 permit ^$
!
router bgp 65200
 address-family ipv4 unicast
  neighbor 10.12.1.1 filter-list 1 out
  neighbor 10.23.1.3 filter-list 1 out
````

### Route-Map:
Provee una gran manera de filtrar y permite un montón de acciones, un permit o deny que incluye una modificación de atributos al gusto. Denegar Implícitamente.

- Extremadamente poderoso. Combina todo

Config
````
ip prefix-list FIRST-RFC1918 permit  192.168.0.0/16 le 32
ip as-path access-list 1 permit _65200$
ip prefix-list SECOND-CGNAT permit 100.64.0.0/10 le 32
!
route-map AS65200IN deny 10
 description Deny any RFC1918 networks via Prefix List Matching
 match ip address prefix-list FIRST-RFC1918
route-map AS65200IN permit 20
 description Change local preference for AS65200 originate route in 100.64.x.x/10
 match ip address prefix-list SECOND-CGNAT
 match as-path 1
 set local-preference 222
route-map AS65200IN permit 30
 description Change the weight for AS65200 originate routes
 match as-path 1
 set weight 65200
route-map AS65200IN permit 40
 description Permit all other routes un-modified
!
router bgp 65100
 neighbor 10.12.1.2 remote-as 65200
 address-family ipv4 unicast
 neighbor 10.12.1.2 route-map AS65200IN in --------
````

> [!NOTE]
> Un vecino BGP no puede usar Distribute ni Prefix en la misma dirección OUT o IN

### Limpiar conexiones BGP

Para un reset fuerte:
- clear ip bgp ip-address 
Para reset suave:
- clear ip bgp ip-address soft --
Para reset en AFI
- claer ip bgp ipv4 unicast [in | out]

### Comunidades:

Sirve para muchas cosas.

Para poder anunciarlo es con 
````
neighbor ip-address send-community [standard | extended | both]
````
Para poder ver las comunidades en formato nuevo es el comando `ip bgp-community new-format`.

Comunidades que si o si deben tener todas las marcas:
- Internet
- No_Advertise
- No_Export
- Local AS (No_Export_SubConfed) Usado en confederaciones

Para el ejemplo de una muy conocida se tiene a NO:
````
se usa el comando con uso de un route map
 set community no-advertise
 set community no-export
 set community local-as
````

Si también tiene parecido a ACL
````
ip community-list 100 permit 333:333
!
route-map COMMUNITY-CHECK deny 10
 description Block Routes with Community 333:333 in it
 match community 100
route-map COMMUNITY-CHECK permit 20
 description Allow routes with either community in it
 set weight 111
!
router bgp 65100
 neighbor 10.12.1.2 remote-as 65200
 address-family ipv4 unicast
 neighbor 10.12.1.2 route-map COMMUNITY-CHECK in
````

- Configurar una comunidad privada para BGP:
````
set community bgp-community [additive]
````
Cuando configuras la comunidad cualquier comunidad que esté existente es sobreescrita, eso se soluciona con `additive`

### Maximos Prefijos:

Limita el número de rutas que un equipo de red puede recibir, normalmente configurado en routers de baja capacidad.

````
neighbor ip-address maximum-prefix prefix-count [warning-percentage] [restart time] [warning-only].

router bgp 65100
 neighbor 10.12.1.2 remote-as 65200
!
 address-family ipv4
  neighbor 10.12.1.2 activate
  neighbor 10.12.1.2 maximum-prefix 7

Neighbor     V      AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
10.12.1.2    4     65200     0       0        1    0    0 00:01:13 Idle (PfxCt) --- Violación ejemplo
````

### Peer Groups:
Facilitan la configuración de varios Peer BGP:

````
router bgp 100
 no bgp default ipv4-unicast
 neighbor AS100 peer-group
 neighbor AS100 remote-as 100
 neighbor AS100 update-source Loopback0
 neighbor 192.168.2.2 peer-group AS100
 neighbor 192.168.3.3 peer-group AS100
 neighbor 192.168.4.4 peer-group AS100
 !
 address-family ipv4
  neighbor AS100 next-hop-self
  neighbor 192.168.2.2 activate
  neighbor 192.168.3.3 activate
  neighbor 192.168.4.4 activate
````

### IOS-XE Peer Templates

## Estructura de configuración:
Sin AFI
````
R1# show running-config | section router bgp
router bgp 65100
 bgp log-neighbor-changes
 aggregate-address 172.16.0.0 255.255.240.0 ------
 redistribute connected
 neighbor 10.12.1.2 remote-as 65200
````
Con AFI
````
R2# show running-config | section router bgp
router bgp 65200
 bgp log-neighbor-changes
 no bgp default ipv4-unicast
 neighbor 10.12.1.1 remote-as 65100
 neighbor 10.23.1.3 remote-as 65300
 !
 address-family ipv4
  aggregate-address 192.168.0.0 255.255.0.0 ----
  redistribute connected
  neighbor 10.12.1.1 activate
  neighbor 10.23.1.3 activate
 exit-address-family
````
