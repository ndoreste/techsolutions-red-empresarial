# TechSolutions · Red empresarial

Práctica integradora de Servicios de Red e Internet (2º ASIR). Red segmentada con VLAN, switch multicapa, OSPF, DHCP con relay y DNS, montada en Cisco Packet Tracer y versionada con Git.

Autor: Nauzet Doreste García

## Red

![Topología](evidencias/39_topologia_final.jpg)

| VLAN | Departamento | Red | Puerta de enlace | Equipo |
|---|---|---|---|---|
| 10 | Administración | 192.168.10.0/24 | 192.168.10.1 | PC-Admin |
| 20 | Ventas | 192.168.20.0/24 | 192.168.20.1 | PC-Ventas |
| 30 | Servicios | 192.168.30.0/24 | 192.168.30.1 | SRV-DHCP (.20), SRV-DNS (.10), PC-SRV |
| 40 | Recursos Humanos | 192.168.40.0/24 | 192.168.40.1 | PC-RRHH |

- MLS encamina entre las VLAN y anuncia sus redes por OSPF (área 0) a R1 por 10.0.0.0/30.
- SRV-DHCP reparte las direcciones de las cuatro VLAN; MLS reenvía las peticiones con `ip helper-address`.
- SRV-DNS resuelve `empresa.local` y `dhcp.local`.

## Cómo comprobarlo

Abrir `packet-tracer/TechSolutions_Doreste_Nauzet.pkt` en Packet Tracer 9 y, desde cualquier PC:

```
ipconfig
ping empresa.local
ping dhcp.local
```

## Trabajo con Git

Cada fase se hizo en su rama y se integró en `main`. Incluye una incidencia provocada y corregida ([documentacion/incidencias.md](documentacion/incidencias.md)), un conflicto resuelto a mano, una fusión con `--no-ff` y un `rebase`.

## Estructura

| Carpeta | Contenido |
|---|---|
| `configuraciones/` | Copia de la configuración en ejecución de MLS, R1 y SW1 |
| `servidores/` | Parámetros del servidor DHCP y del servidor DNS |
| `documentacion/` | Direccionamiento, topología e incidencias |
| `evidencias/` | Capturas de pantalla de las pruebas |
| `packet-tracer/` | Fichero `.pkt` de la red |

## Aviso

Git guarda copias de las configuraciones, pero no las aplica en Packet Tracer: cada cambio se hace primero en el equipo y después se registra aquí.
