# Laboratorios de Redes - Cisco Packet Tracer

Prácticas hechas en Cisco Packet Tracer 9.2.0. Cada carpeta tiene el archivo `.pkt` y la guía con las respuestas.

| Práctica | Tema |
|---|---|
| 1.2.11 | Configuración básica del switch (S1 + PC-A, IPv4/IPv6, Telnet) |
| 1.6.8 | Respaldo y restauración de configuraciones |
| 1.7.3 | Configuración básica del router (R1 ISR4321, SSH, IPv6, loopback) |
| 2.6.2 | CDP y LLDP |
| Red RIPv2 Correo | Dos routers 2911 por serial con RIPv2, servidor de correo y página web |

## Red RIPv2 Correo

Hay tres copias, cada una con direcciones diferentes:

| Copia | Red A | Serial | Red B | Servidor |
|---|---|---|---|---|
| 1 | 87.0.0.0 /8 | 113.0.0.0 /8 | 163.47.0.0 /16 | 87.0.0.100 |
| 2 | 42.0.0.0 /8 | 98.0.0.0 /8 | 141.83.0.0 /16 | 42.0.0.100 |
| 3 | 19.0.0.0 /8 | 121.0.0.0 /8 | 177.29.0.0 /16 | 19.0.0.100 |

- Router A y Router B: G0/0 hacia el switch, S0/0/0 entre routers (Router A es DCE, clock rate 64000).
- Contraseñas: enable secret `class`, consola y vty `cisco`, con `service password-encryption`.
- Correo con dominio gmail.com: pc1a, cisco, casa y andresrojas (celular).
- Página web en el servidor: `http://<IP del servidor>` desde cualquier PC.
