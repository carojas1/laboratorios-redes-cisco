# Laboratorios de Redes - Cisco Packet Tracer

Prácticas hechas en Cisco Packet Tracer 9.2.0. Cada carpeta tiene el archivo `.pkt` y la guía con las respuestas.

| Práctica | Tema |
|---|---|
| 1.2.11 | Configuración básica del switch (S1 + PC-A, IPv4/IPv6, Telnet) |
| 1.6.8 | Respaldo y restauración de configuraciones |
| 1.7.3 | Configuración básica del router (R1 ISR4321, SSH, IPv6, loopback) |
| 2.6.2 | CDP y LLDP |
| Red RIPv2 Correo | Dos routers 2911 por serial con RIPv2/RIPng, DHCP/DHCPv6, DNS, correo y web con dominio .com |

## Red RIPv2 Correo

Tres copias, cada una con su dominio, sus direcciones y sus claves (no se repiten):

| Copia | Dominio | Red A | Serial | Red B | Servidor |
|---|---|---|---|---|---|
| 1 | christian.com | 87.0.0.0 /8 · 2001:DB8:87::/64 | 113.0.0.0 /8 · 2001:DB8:113::/64 | 163.47.0.0 /16 · 2001:DB8:163::/64 | 87.0.0.100 · 2001:DB8:87::100 |
| 2 | andres.com | 42.0.0.0 /8 · 2001:DB8:42::/64 | 98.0.0.0 /8 · 2001:DB8:98::/64 | 141.83.0.0 /16 · 2001:DB8:141::/64 | 42.0.0.100 · 2001:DB8:42::100 |
| 3 | rojas.com | 19.0.0.0 /8 · 2001:DB8:19::/64 | 121.0.0.0 /8 · 2001:DB8:121::/64 | 177.29.0.0 /16 · 2001:DB8:177::/64 | 19.0.0.100 · 2001:DB8:19::100 |

- Router A y Router B: G0/0 hacia el switch (G a G), S0/0/0 entre routers (S a S). Router A es DCE (clock rate 64000).
- Enrutamiento: RIPv2 para IPv4 y RIPng para IPv6.
- Las PCs y el celular toman su IP solas: DHCP para IPv4 y DHCPv6 con estado para IPv6 (pools en cada router).
- Servidor: DNS (registros A y AAAA para el dominio, www y mail), web HTTP y HTTPS con la hoja de vida, y correo SMTP/POP3.
- Claves cifradas con `service password-encryption`; todas las configuraciones guardadas con `copy running-config startup-config`.

### Configuraciones para armarlo en físico

En `Red RIPv2 Correo/configuraciones/` está cada copia con un `.txt` por equipo (RouterA, RouterB, SwitchA, SwitchB) listo para pegar en la consola, y un `LEEME.txt` con la tabla de IPs, las claves, las cuentas de correo y los comandos de prueba. `index.html` es la plantilla de la hoja de vida.

### Pruebas

- Navegador de una PC: `http://www.<dominio>` y `https://www.<dominio>`
- Correo de PC1-A (red A) a profesor@<dominio> (PC1-B, red B)
- `ipconfig /all`, `ping www.<dominio>`, `show ipv6 route`, `show ip dhcp binding`
