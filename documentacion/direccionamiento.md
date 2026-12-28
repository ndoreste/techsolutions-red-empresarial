# Direccionamiento

| Segmento | Red | Puerta de enlace |
|---|---|---|
| VLAN 10 · Administración | 192.168.10.0/24 | 192.168.10.1 |
| VLAN 20 · Ventas | 192.168.20.0/24 | 192.168.20.1 |
| VLAN 30 · Servicios | 192.168.30.0/24 | 192.168.30.1 |
| VLAN 40 · RRHH | 192.168.40.0/24 | 192.168.40.1 |
| Enlace R1 - MLS | 10.0.0.0/30 | R1: 10.0.0.2 · MLS: 10.0.0.1 |

| Servidor | Dirección fija |
|---|---|
| DNS | 192.168.30.10 |
| DHCP | 192.168.30.20 |

Todos los clientes reciben su configuración por DHCP.

## Rangos repartidos por DHCP

| VLAN | Primera dirección | Máximo de clientes |
|---|---|---|
| 10 | 192.168.10.50 | 100 |
| 20 | 192.168.20.50 | 100 |
| 30 | 192.168.30.50 | 100 |
| 40 | 192.168.40.50 | 100 |
