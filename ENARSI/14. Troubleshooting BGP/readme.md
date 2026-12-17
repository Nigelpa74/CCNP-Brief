## Temas principales:
- Problemas con adyacencias de vecinos
- Rutas BGP
- Selección de ruta BGP
- IPV6 BGP

### Caso ante ACL que bloquean la salida.
Si se tiene un acl con regla que hace `deny tcp any any eq bgp`. Según no se podría formar la sesión BGP, pero si es posible formar bgp del lado cliente/servidor. El router SERVER usa del puerto TCP 179 y el CLIENTE usa un puerto efemérido.

La forma de decidir es con el comando `neighbor ip_address transport connection-mode {active | passive}`.

- ACTIVE quieres que el router inicie la conexión, por ende es CLIENTE
- PASSIVE el router esperará conexiones, por ende es SERVIDOR

### TTL expiración:

- Ver el TTL que se forma un PEER es con `show bgp ipv4 unicast neighbors | include BGP neighbor|TTL`

- En caso de necesitar más saltos TTL como por ejemplo en eBGP se puede hacer con el comando `neighbor ip_address ebgp-multihop [TTL]`

### Regla de Split-Horizon:
La regla establece que si un router BGP recibe una ruta BGP DE UN iBGP par, este no debe ser anunciado hacia otro router que sea iBGP. *Si iBGP e iBGP no se comparten rutas por esa regla*.

- Para verificar que ruta esta teniendo una falla RIB se usa `show bgp ipv4 unicast rib-failure`

### Filtrado de rutas:
Comando para que ver que rutas nos da el vecino BGP `show bgp ipv4 unicast neighbors ip_address routes`, este solo muestra rutas después de pasar por filtros locales.

Para ver que rutas anuncia el vecino antes de que se apliquen filtros es con el comando `show bgp ipv4 unicast neighbors ip_address advertised-routes`.

Ver si algo filtra, es con `show ip protocols`

## Casos y comandos diagnósticos:
- debug ip routing
- debug ip bgp
- debug ip bgp updates

Hay caso de rutas ipv6 siendo intercambiadas por bgp con ipv4. En ese caso el next hop mayormente necesita ser corregido.

````
route-map CHANGE-NH permit 10
    set ipv6 next-hop 2001:db8:12::2
    exit
router bgp 65502
    address-family ipv6 unicast
        neighbor 1.1.1.1 route-map CHANGE-NH out
````
Para evitar posibles casos pesados como estos define un neighbor con ipv6 y activalo en address family ipv6

### ASN INCORRECTO.
Visto por mensaje log y show running

### FILTRO APLICADO.
Visto por `show bgp ipv4 unicast neighbors | i prefix`. Pero mejor asegurar con `show run | s router bgp`

### ROUTER MAP APLICADO.
En este caso por local preference indicado por el vecino. Se ve con `show runn | s router bgp`

### CASO MP-BGP
Falto quitar el NO en activate neighbor.