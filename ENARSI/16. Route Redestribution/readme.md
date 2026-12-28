## Conceptos Generales:
Redistribución, el arte de pasar rutas del RIB local hacia el protocolo de enrutamiento local.
- Redistribuir BGP por defecto lo hace con las rutas EXTERNAS. Si quieres también las internas se usa el comando `bgp redistribute-internal`

Una ruta DEBE EXISTIR en la RIB para ser redistribuido.

## Métrica SEED:
Cada protocolo provee una `métrica semilla` al momento de redistribuir que permite el protocolo destino calcular la mejor ruta.

Protocolo|Default Seed Metric
:---|:---
EIGRP|Infinito. Rutas con eso no son instaladas x default
OSPF|Rutas al tipo externo 2. Rutas de BGP con seed de 1, cualquier otro 20
BGP|Origen a Incompleto, MED = a la métrica del IGP y el WEIGHT puesto a 32,768

## Configuración de protocolo específico:
````
redistribute {connected | static | eigrp as-number | ospf process-id [match {internal | external [1|2]}] | bgp as-number} [destination-protocol-options] [route-map route-map-name]
````
- Route-map llegó para ayudar en el filtro:

Primero los match:
Match|Descripción
:---|:---
match interface interface-type interface-number|Seleccionado en base a interfaz OUTBOUND
match route-type {external \[type-1 \| type-2] \| internal \| local \| nssa-external \[type-1 \| type-2]}|Seleccionar prefijos basado en: external(External BGP,EIGRP,OSPF). internal(Internal EIGRP o intra-area/inter-area rutas OSPF). local(Rutas BGP generadas Local). nssa-external

Luego las acciones:
Acción|Descripción
:---|:---
set as-path prepend {as-number-pattern \| last-as 1-10} | Agrega AS_PATHs para el prefijo de red que encaje.
set ip next-hop {ip-address \| peer-address \| self} |Manipulación del siguiente salto. En BGP sería el peer-address o self
set local-preference 0-4294967295 |Configura BGP PA preferencia local
set metric {+value \| -value \| value} value=<0=<4294967295 | Modifica la métrcia existente
set origin {igp | incomplete}|Configura el origen BGP PA
set weight 0-65535 |Configura el WEIGHT BGP PA

### Conectado:
Común usado en BGP pero puede ser limitado:

Ejemplo:
````
router bgp 65100
 address-family ipv4
  redistribute connected route-map RM-LOOPBACK0
!
route-map RM-LOOPBACK0 permit 10
 match interface Loopback0
````
### BGP:
Default BGP solo distribuye EXTERNOS. Para cambiar ello se usa `bgp redistribute-internal`, es importante usar route-map para limitar la cantidad de rutas que se importa.

### Comportamiento específicos de destino:
Sección para explicar comportamiento específicos en protocolos.

### EIGRP:
Rutas externas en EIGRP tiene un AD de 170 y la métrica a infinito. A menos que sea redistribuir de EIGRP a otro EIGRP donde todo pasa igual.

Para empezar a redistribuir asi de default se puede con el comando `default-metric bandwidth delay(decenas de microseconds) reliability load mtu` o sino incluirlo por separado en redistribución `redistribute source-protocol [metric bandwidth delay(microseconds) reliability load mtu] [route-map route-map-name]`.

Config Clásica:
````
R2 (AS Classic Configuration)
router eigrp 100
 default-metric 1000000 1 255 1 1500 ------
 network 10.23.1.0 0.0.0.255
 redistribute ospf 1
````
Config Nombrada:
````
router eigrp EIGRP-NAMED
 address-family ipv4 unicast autonomous-system 100
  topology base
   default-metric 1000000 1 255 1 1500 ------
   redistribute ospf 1 ------
  exit-af-topology
  network 10.23.1.0 0.0.0
----------------------------------------
router eigrp EIGRP-NAMED
 address-family ipv4 unicast autonomous-system 100
  topology base
   redistribute bgp 65100 metric 1000000 1 255 1 1500 ------
  exit-af-topology
  network 10.23.1.0 0.0.0
 exit-address-family
````

También modificable por route-map los valores K.
````
R2
router eigrp 100
 network 10.23.1.0 0.0.0.255
 redistribute ospf 1 route-map OSPF-2-EIGRP ------
!
route-map OSPF-2-EIGRP permit 10
 set metric 1000000 1 255 1 1500 ------
````

### EIGRP a EIGRP:
Son panas y se redistribuyen izi.

Config Clásica:
````
router eigrp 10
 network 10.12.1.0 0.0.0.255
 redistribute eigrp 20 ------
router eigrp 20
 network 10.23.1.0 0.0.0.255
 redistribute eigrp 10 ------
````
Config Nombrada:
````
router eigrp EIGRP-NAMED-20
 address-family ipv4 unicast autonomous-system 20
  topology base
   redistribute eigrp 30 ------
  exit-af-topology
  network 10.23.1.0 0.0.0.255
!
router eigrp EIGRP-NAMED-30
 address-family ipv4 unicast autonomous-system 30
  topology base
   redistribute eigrp 20 ------
  exit-af-topology
  network 10.34.1.0 0.0.0.255
exit-address-family
````

### OSPF:
La distancia administrativa de 110 lo mantiene tanto para **intra-area, inter-area y rutas externas OSPF**. Los externos son E1 y E2, siendo E2 por defecto. La seed métrica para BGP es 1 y 20 para tosos los demás.

- E1 es donde hace cálculos la métrica de distribución ++ hace que la métrica suba.
- E2 Se mantiene igual métrica de dsitribución por mas lejos que estee. Si hay 2 rutas con las mismas métricas, se usa el de bajo costo.

Comando general:
````
redistribute source-protocol [subnets] [metric metric] [metric-type {1|2}] [tag 0-4294967295] [route-map route-map-name]
````
Si la palabra **subnets** no se incluye solo se distribuye la redes **classfull**.

Config:
````
router ospf 2
 router-id 192.168.2.2
 network 10.23.1.0 0.0.0.255 area 0
 redistribute eigrp 100 subnets ------
````

### OSPF a OSPF:
Las métricas de ruta se mantienen durante distribución. Adicional acá un ejemplo exportando con el tipo de externo 1.

Config:
````
router ospf 1
 redistribute ospf 2 subnets metric-type 1 ------
 network 10.12.1.0 0.0.0.255 area 0
router ospf 2
 redistribute ospf 1 subnets metric-type 1
 network 10.23.1.0 0.0.0.255 area 1
````

### BGP:
BGP como path vector protocol.Cuando se redistribuye se cumple si o si lo siguiente:
- Origen Incompleto
- El siguiente-salto es la ip del protocolo fuente.
- Weight a 32,768
- El MED es la métrica del protocolo origen.

Config
````
router bgp 65100
 no bgp default ipv4-unicast
 neighbor 10.23.1.2 remote-as 65100
 !
 address-family ipv4
  bgp redistribute-internal ------
  network 10.23.1.0 mask 255.255.255.0
  redistribute eigrp 100 ------
  neighbor 10.23.1.2 activate
 exit-address-family
````
En el caso de ospf para distribuir rutas externas es con `match external [1|2]`