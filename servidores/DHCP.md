# Servidor DHCP (SRV-DHCP)

| Parámetro | Valor |
|---|---|
| IP | 192.168.30.20 |
| Máscara | 255.255.255.0 |
| Puerta de enlace | 192.168.30.1 |
| DNS | 192.168.30.10 |

## Pools

| Pool | Red | Puerta de enlace | DNS | Primera IP | Máximo |
|---|---|---|---|---|---|
| ADMIN | 192.168.10.0/24 | 192.168.10.1 | 192.168.30.10 | 192.168.10.50 | 100 |
| VENTAS | 192.168.20.0/24 | 192.168.20.1 | 192.168.30.10 | 192.168.20.50 | 100 |
| SERVICIOS | 192.168.30.0/24 | 192.168.30.1 | 192.168.30.10 | 192.168.30.50 | 100 |
| RRHH | 192.168.40.0/24 | 192.168.40.1 | 192.168.30.10 | 192.168.40.50 | 100 |

Las direcciones por debajo de .50 quedan reservadas para puertas de enlace y servidores.

## DHCP Relay

En MLS, las interfaces VLAN 10, 20 y 40 llevan `ip helper-address 192.168.30.20`, porque la petición DHCP es una difusión y no pasa de una red a otra. La VLAN 30 no lo necesita: el servidor está en la misma subred y recibe la difusión directamente.

## Problema encontrado

Packet Tracer crea un pool `serverPool` que no se puede borrar y que apunta a la red del propio servidor. Con 0 usuarios seguía teniendo prioridad sobre SERVICIOS y PC-SRV no recibía dirección. Se movió a una red sin uso (192.168.99.0).

## Evidencias

![Pools](../evidencias/10_dhcp_pools.jpg)
![Relay](../evidencias/12_mls_helper.jpg)
![PC-Admin](../evidencias/13_admin_dhcp.jpg)
![PC-Ventas](../evidencias/16_ventas_dhcp.jpg)
![PC-SRV](../evidencias/19_srv_dhcp.jpg)
![PC-RRHH](../evidencias/31_rrhh_dhcp.jpg)
![Pool RRHH](../evidencias/30_dhcp_pool_rrhh.jpg)
