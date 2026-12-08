# PROMPT 2 — Nodo ZTNA + VPN WireGuard + Firewall DNS para la Empresa (Preguntas a TI + Despliegue)

> Copia y pega el bloque completo en Claude. Está dividido en **2 fases**: primero lo que debes preguntar/levantar con TI antes de tocar servidores, y luego la continuación del despliegue en Ubuntu Server 24.04 LTS.

```text
Actúa como ingeniero de sistemas Linux, redes y ciberseguridad en Chile.

OBJETIVO DEL PROYECTO:
En mi empresa usan Wi-Fi con firewall y restricciones, pero los trabajadores remotos no tienen una VPN corporativa que los conecte bajo ese mismo firewall, filtrado y trazabilidad.
Queremos implementar un nodo corporativo de acceso remoto seguro (ZTNA + VPN WireGuard con NetBird + Firewall DNS con AdGuard Home + base de logs/auditoría) para que los empleados remotos se conecten con identidad verificada, hereden las restricciones y filtrado de red de la oficina y queden auditados.

TRABAJEMOS EN 2 FASES ESTRICTAMENTE ORDENADAS (no saltes a la Fase 2 hasta que te traiga las respuestas de TI):

================================================================================
FASE 1 — ANÁLISIS PREVIO Y QUÉ PREGUNTAR A TI ANTES DE IMPLEMENTAR
================================================================================
Primero:
1. Ayúdame a revisar qué información ya puedo sacar hoy desde el laptop corporativo Windows (solo lectura, sin modificar nada: si está en AD/Entra ID con `dsregcmd /status`, si usa proxy/PAC con `netsh winhttp show proxy`, perfiles Wi-Fi y si ya existe alguna VPN).
2. Confírmame y afina este checklist de preguntas que debo hacerle mañana a TI para definir cómo conectarnos e integrarnos con el firewall actual:
   - ¿Qué firewall o router activo tienen hoy en la oficina (FortiGate, Mikrotik, UniFi, pfSense/OPNsense, Sophos, router ISP) y si ya soporta VPN o trabajará delante de nuestro nodo Ubuntu?
   - ¿Qué restricciones exactas aplican hoy al Wi-Fi de oficina (bloqueos DNS/categorías, bloqueo de puertos, proxy HTTP/HTTPS con certificado, acceso solo a ciertos sistemas)?
   - ¿Cuáles son las subredes/VLANs internas (Wi-Fi oficina, servidores, invitados, cámaras/NVR) y a qué IPs/servicios internos necesitan acceder los remotos?
   - ¿Tienen IP pública fija o CGNAT, y cuánto ancho de banda de subida (upload) tiene el enlace? (clave para decidir entre **Exit Node Full-Tunnel `0.0.0.0/0`** por la oficina vs. **Subnet Router + DNS Firewall** vs. Exit Node en VPS en Chile).
   - ¿En qué servidor o hipervisor (Proxmox, VMware, Hyper-V, KVM o mini-PC Linux dedicado por cable Ethernet + IP fija) podemos levantar el Ubuntu Server 24.04 LTS?
   - ¿Cuántos trabajadores remotos son y qué proveedor de identidad/correo usan (Google Workspace, Microsoft Entra ID / 365)? (para evaluar NetBird Cloud Free hasta 5 usuarios vs. NetBird Self-Hosted 100% open source).
   - ¿Tienen un SIEM/servidor de logs donde reenviar registros, y los laptops remotos son corporativos o personales BYOD? (por límites legales en Chile: Código del Trabajo Art. 5 y 154 sobre aviso en Reglamento Interno, Ley N° 21.663 ANCI si aplica y Ley N° 21.719 de Protección de Datos vigente desde octubre 2027).

Detente aquí y espera que te traiga las respuestas de TI antes de generar la configuración definitiva.

================================================================================
FASE 2 — CONTINUACIÓN: DESPLIEGUE EN UBUNTU SERVER 24.04 (CUANDO TE DÉ LOS DATOS DE TI)
================================================================================
Una vez que te entregue las respuestas de TI:
1. Recomienda la topología exacta (Exit Node `0.0.0.0/0` vs. Subnet Router, apertura opcional de UDP `51820` en el firewall actual, y cómo alinear las reglas de AdGuard Home / UFW con las restricciones que ya usa TI).
2. Genera el script Bash idempotente `desplegar_nodo.sh` para Ubuntu Server 24.04 LTS usando EXCLUSIVAMENTE paquetes y clientes oficiales (sin programar apps VPN desde cero), cumpliendo obligatoriamente:
   - IP Forwarding permanente (`net.ipv4.ip_forward = 1`, `net.ipv6.conf.all.forwarding = 1`).
   - Cliente/peer oficial de NetBird desde su repositorio APT (`https://pkgs.netbird.io/debian`).
   - Liberación segura del puerto `53` en `systemd-resolved` (`/etc/systemd/resolved.conf.d/adguardhome.conf` con `DNSStubListener=no` y `DNS=1.1.1.1 9.9.9.9` temporal para NO cortar DNS durante el despliegue) + instalación oficial de AdGuard Home.
   - Evitar el conflicto conocido de NetBird ocupando el puerto `53` en la IP VPN (`100.x.y.z`): levantar el peer servidor con `sudo netbird up --disable-dns --dns-resolver-address 127.0.0.1:5053` y comprobar con `ss -tulnp | grep ":53 "` que escucha únicamente `AdGuardHome`.
   - Base de logs y firewall: `journald` persistente, `rsyslog`, `auditd`, `DEFAULT_FORWARD_POLICY="ACCEPT"` en `/etc/default/ufw`, reglas UFW seguras (`22/tcp` primero, `53`, `3000` inicial, `80`, `443`, `51820/udp`) y script `/usr/local/bin/estado_nodo.sh`.
   - Logging dedicado en `/var/log/despliegue_nodo.log` (configurable con `LOG_FILE`), BANNER BIEN GRANDE en rojo/mayúsculas ante cualquier fallo mostrando descripción, últimas líneas del error y ruta exacta del log para corregirlo en el script, y resumen final de "PASO A PASO: LO QUE SE HIZO CON ÉXITO" y "LO QUE FALTA / PENDIENTE".
3. Guíame luego paso a paso en el panel de NetBird (desactivar `Login Expiration` en el peer servidor, configurar Exit Node o Subnet Route, y agregar `100.x.y.z:53` en DNS Nameservers para no modificar manualmente el IPv4 de Windows) y en las pruebas desde los clientes Windows con la app oficial de NetBird.
```
