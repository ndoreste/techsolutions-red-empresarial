# Topología

Descripción de la red: red de TechSolutions con un switch multicapa como núcleo, el departamento de Administración en la VLAN 10, el de Ventas en la VLAN 20 y el de Recursos Humanos en la VLAN 40.

| Origen | Puerto | Destino | Puerto |
|---|---|---|---|
| R1 | G0/0 | MLS | G0/1 |
| MLS | Fa0/1 | PC-Admin | Fa0 |
| MLS | Fa0/2 | PC-Ventas | Fa0 |
| MLS | Fa0/24 | SW1 | Fa0/24 (trunk) |
| SW1 | Fa0/1 | SRV-DHCP | Fa0 |
| SW1 | Fa0/2 | SRV-DNS | Fa0 |
| SW1 | Fa0/3 | PC-SRV | Fa0 |
| SW1 | Fa0/4 | PC-RRHH | Fa0 |
