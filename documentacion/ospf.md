# OSPF (área 0)

| Equipo | Router ID | Redes anunciadas | Interfaces pasivas |
|---|---|---|---|
| MLS | 1.1.1.1 | 10.0.0.0/30, 192.168.10.0/24, 192.168.20.0/24, 192.168.30.0/24, 192.168.40.0/24 | Vlan10, Vlan20, Vlan30, Vlan40 |
| R1 | 2.2.2.2 | 10.0.0.0/30 | ninguna |

## Vecindad

R1 y MLS llegan al estado FULL por el enlace 10.0.0.0/30. MLS es BDR y R1 DR.

## Rutas que aprende R1

```
O 192.168.10.0/24 [110/2] via 10.0.0.1, GigabitEthernet0/0
O 192.168.20.0/24 [110/2] via 10.0.0.1, GigabitEthernet0/0
O 192.168.30.0/24 [110/2] via 10.0.0.1, GigabitEthernet0/0
O 192.168.40.0/24 [110/2] via 10.0.0.1, GigabitEthernet0/0
```

## Explicación

**Ventajas de OSPF.** Aprende las rutas solo, sin escribirlas a mano en cada equipo; si cambia un enlace o se añade una red, los demás se enteran y recalculan. Elige el camino por coste (según el ancho de banda) y no por número de saltos, y permite dividir redes grandes en áreas.

**Ser vecino.** Dos equipos del mismo enlace intercambian saludos (hello) con los mismos parámetros (área, temporizadores y máscara). Cuando además han igualado su base de datos de enlaces, el estado es FULL.

**Por qué MLS necesita `ip routing`.** Un switch multicapa arranca funcionando en capa 2. Sin `ip routing` las interfaces VLAN tendrían dirección, pero el equipo no reenviaría paquetes entre redes ni podría ejecutar OSPF.

**Por qué en la tabla de MLS sus redes no salen como OSPF.** Las tiene directamente conectadas (letra C). Una red conectada tiene distancia administrativa 0 y gana a cualquier ruta OSPF (110). Las anuncia a R1, que sí las ve con la letra O.

**Interfaces pasivas.** En las VLAN de usuarios no hay ningún router, así que MLS anuncia esas redes pero no envía saludos por ellas.

## Comandos de verificación

- `show ip ospf neighbor` en MLS y R1: estado FULL.
- `show ip route` en R1: cuatro rutas O hacia las VLAN.
- `show ip protocols` en MLS: redes anunciadas e interfaces pasivas.
