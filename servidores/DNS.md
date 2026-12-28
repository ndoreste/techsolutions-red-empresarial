# Servidor DNS (SRV-DNS)

| Parámetro | Valor |
|---|---|
| IP | 192.168.30.10 |
| Máscara | 255.255.255.0 |
| Puerta de enlace | 192.168.30.1 |

## Registros A

| Nombre | Dirección |
|---|---|
| empresa.local | 192.168.30.10 |
| dhcp.local | 192.168.30.20 |

El dominio `.local` se usa solo con fines educativos.

## Pruebas

`ping empresa.local` y `ping dhcp.local` resuelven desde Administración, Ventas, Servicios y Recursos Humanos.

![Registros](../evidencias/11_dns_registros.jpg)
![Administración](../evidencias/15_admin_pruebas_b.jpg)
![Ventas](../evidencias/18_ventas_pruebas_b.jpg)
![Servicios](../evidencias/21_srv_pruebas_b.jpg)
![Recursos Humanos](../evidencias/35_rrhh_pruebas_b.jpg)
