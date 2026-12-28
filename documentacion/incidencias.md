# Incidencias

## INC-01 · Ventas sin configuración de red

Punto de partida: versión funcional de `main`, con PC-Ventas recibiendo 192.168.20.50 por DHCP.

### Síntomas
PC-Ventas no obtiene configuración: `ipconfig /renew` responde `DHCP request failed` y `ping empresa.local` no resuelve el nombre. Antes del cambio recibía 192.168.20.50.

### Diagnóstico

| Comando | Resultado |
|---|---|
| `ipconfig /renew` (PC-Ventas) | DHCP request failed |
| `show ip interface vlan 20 \| include Helper` | Helper address is 192.168.30.200 |
| `git log --oneline` | El último commit cambia el DHCP Relay de Ventas |
| `git diff HEAD~1 HEAD` | La línea `ip helper-address` pasa de .30.20 a .30.200 |

### Causa
El DHCP Relay de la VLAN 20 apuntaba a 192.168.30.200, una dirección donde no hay ningún servidor.

### Commits
- Introduce el error: `09d5454`
- Lo corrige: `8fd00ff`

### Solución
```
interface vlan 20
 no ip helper-address 192.168.30.200
 ip helper-address 192.168.30.20
```

### Evidencias
Antes (con el fallo):

![Configuración errónea](../evidencias/22_incidencia_config_erronea.jpg)
![Síntoma](../evidencias/23_incidencia_sintoma.jpg)

Después:

![Diagnóstico y arreglo](../evidencias/24_incidencia_diagnostico_arreglo.jpg)
![Servicio recuperado](../evidencias/25_incidencia_recuperado.jpg)
