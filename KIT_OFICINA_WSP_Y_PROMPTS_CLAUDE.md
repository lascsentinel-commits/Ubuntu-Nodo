# Kit de Oficina: Preguntas para TI y Prompts para Claude (Cámaras + ZTNA/VPN/DNS Firewall)

> Archivo listo para enviarte por WhatsApp y copiar/pegar en Claude mañana en la oficina.
> **Nota legal (Chile — Ley N° 21.459):** Antes de ejecutar cualquier escaneo o auditoría sobre la red Wi-Fi o las cámaras de la empresa, obtén **autorización expresa por escrito** (correo o ticket de TI/Gerencia) indicando el alcance permitido.

---

## PARTE 1 — Qué debes preguntar mañana a TI en la oficina

### A) Preguntas para implementar el Nodo de Acceso Remoto Seguro (ZTNA + VPN WireGuard + Firewall DNS)
Lleva estas preguntas para saber **cómo conectarte**, **qué ya tienen** y **si conviene integrar su firewall actual o levantar el nodo Ubuntu detrás de él**:

1. **¿Qué marca/modelo de Firewall o Router tienen hoy en el borde?** *(ej. Fortinet FortiGate, Mikrotik, Ubiquiti UniFi, pfSense/OPNsense, Sophos, Cisco, o router de ISP).*
   - *Por qué importa:* Si ya tienen FortiGate/OPNsense/UniFi, quizás ya soportan VPN o reglas por VLAN; si es un router básico o el firewall actual no tiene VPN para remotos, nuestro **Ubuntu Server + NetBird + AdGuard Home** entra directo como **Exit Node / Subnet Router** detrás de ese firewall para que los remotos hereden exactamente sus restricciones e IP de salida.
2. **¿Qué restricciones y bloqueos aplican hoy al Wi-Fi de empleados?**
   - ¿Filtran solo por DNS/categorías, por reglas de IP/puertos, o usan proxy HTTPS con certificado corporativo?
   - ¿Bloquean redes sociales, IA, torrents, descargas o puertos específicos?
3. **¿Cuál es el esquema de redes / VLANs y subredes internas?**
   - ¿Cuál es el segmento CIDR del Wi-Fi de oficina (ej. `192.168.10.0/24`)?
   - ¿Hay una VLAN aparte para servidores, otra para invitados y otra para cámaras/NVR?
   - ¿A qué servidores, carpetas compartidas o aplicaciones internas deben llegar los trabajadores remotos?
4. **¿Tienen IP pública fija / fibra simétrica y cuánto ancho de banda de subida (upload) hay en la oficina?**
   - *Por qué importa:* Si 20 empleados usan **Exit Node (`0.0.0.0/0` Full-Tunnel)**, todas sus videollamadas y navegación saldrán por el enlace de subida de la oficina. Si el upload es bajo, conviene hacer **Split-Tunnel** (solo recursos internos + DNS filtrado por AdGuard) o montar el Exit Node en una VPS en Chile. (Con **NetBird** ni siquiera necesitas abrir puertos entrantes en el router si están tras CGNAT, aunque abrir UDP `51820` mejora la conexión directa P2P).
5. **¿Dónde podríamos alojar el nodo Ubuntu Server en la oficina?**
   - ¿Tienen un servidor Proxmox / VMware / Hyper-V / KVM o un mini-PC Linux dedicado conectado por cable Ethernet (no Wi-Fi) con IP estática y UPS?
6. **¿Cuántos usuarios remotos se conectarán y qué sistema de identidad usan?**
   - ¿Usan Google Workspace, Microsoft 365 / Entra ID, o correos corporativos? *(El plan gratuito de NetBird nube cubre hasta 5 usuarios / 100 pares; para más usuarios se puede autoalojar NetBird Server 100% open source en un servidor propio o usar plan comercial).*
7. **Logs, retención y marco laboral (Ley 21.663 / Ley 21.719 / Código del Trabajo):**
   - ¿Tienen ya un SIEM o servidor de logs donde reenviar los eventos de AdGuard/rsyslog?
   - ¿Los equipos de los trabajadores remotos son corporativos o personales (BYOD)? *(Recordar que en Chile el monitoreo de navegación/DNS debe aplicarse sobre equipos corporativos, con aviso previo e incluido en el Reglamento Interno).*

---

### B) Preguntas sobre las Cámaras IP / NVR (antes de auditar)
1. **Autorización formal:** *"¿Me autorizan por correo/mensaje a hacer un descubrimiento pasivo/defensivo desde la red Wi-Fi (`nmap`, `arp-scan`/ARP, sonda ONVIF y revisión de cabeceras web sin fuerza bruta) para verificar si las cámaras están aisladas o expuestas?"*
2. **Alcance:**
   - ¿Las cámaras y el NVR/DVR están en la misma red del Wi-Fi o en una VLAN aparte?
   - ¿Qué subred(es) o IPs corresponden al NVR/cámaras (ej. `192.168.20.0/24`)?
   - Si ya te dieron acceso o están en la misma red, **primero probamos si desde el Wi-Fi normal de un empleado se ven directamente sin pedir credenciales especiales** (eso ya sería un hallazgo crítico de falta de segmentación para el informe a TI).

---

## PARTE 2 — PROMPT 1 para Claude (Auditoría de Cámaras desde Windows / Ubuntu en WSL 2)

> Copia y pega TODO el bloque siguiente a Claude cuando estés en la oficina conectado al Wi-Fi autorizado, usando tu laptop Windows con Ubuntu en WSL 2:

```text
Actúa como ingeniero de ciberseguridad defensiva y sistemas Linux en Ubuntu sobre WSL 2 (Windows 11).
Estoy conectado físicamente al Wi-Fi autorizado de la oficina y tengo autorización de TI para realizar una auditoría defensiva NO intrusiva (sin fuerza bruta ni explotación) para comprobar si las cámaras IP / NVR están aisladas o accesibles desde la red Wi-Fi de usuarios.

Necesito que trabajemos paso a paso y hagas lo siguiente:
1. Primero ayúdame a verificar en Ubuntu (WSL 2) si estamos en modo NAT (donde Ubuntu ve una IP virtual 172.x) o en modo Mirrored, y explícame cómo instalar las herramientas necesarias: `nmap`, `curl`, `python3`, `arp-scan` y `ffuf`.
2. Desconectaré temporalmente cualquier VPN/Exit Node (como NetBird) en Windows para no interferir con la red local.
3. Crea un script Bash llamado `auditar_camaras_red.sh` que NO asuma ninguna subred fija, sino que detecte automáticamente la interfaz Wi-Fi real, la IP local, el gateway y el segmento CIDR exacto:
   - Si detecta WSL 2 en modo NAT (via `/proc/version` y `powershell.exe`), debe consultar a Windows (`Get-NetRoute` + `Get-NetIPAddress`, excluyendo adaptadores virtuales como NetBird, Tailscale, vEthernet, WSL, VMware, VirtualBox) para obtener el adaptador Wi-Fi físico real y su CIDR.
   - En modo `--dry-run`, solo debe mostrar el entorno detectado, interfaz, IP, gateway, CIDR y herramientas disponibles sin enviar paquetes.
4. El script debe ejecutar estas 6 etapas no intrusivas (si el segmento es mayor a /22 debe pedir confirmación `--force-large`):
   - Etapa 1 (Capa 2 MAC + Fabricante OUI): en Linux/Mirrored usar `arp-scan`; en WSL 2 NAT hacer primero ping sweep `nmap -sn -n` para poblar la tabla ARP de Windows, extraer vecinos con `Get-NetNeighbor` vía `powershell.exe` y resolver fabricantes OUI con `/usr/share/nmap/nmap-mac-prefixes`.
   - Etapa 2 (ONVIF WS-Discovery UDP 3702 multicast `239.255.255.250`): enviarlo desde Windows vía `powershell.exe` si estamos en WSL 2 NAT, o desde Python si estamos en Mirrored/Linux.
   - Etapa 3 (`nmap` dirigido solo a hosts activos): usar `-sT` en WSL 2 NAT (y `-sS` con fallback `-sT` en Mirrored/Linux) sobre puertos típicos de cámaras/NVR: `21,22,23,80,81,88,443,554,1935,3702,5000,5554,7000,8000,8001,8008,8080,8081,8443,8554,8899,9000,9001,34567,37777,37778,49152` con `--open -sV` y scripts `http-title,http-server-header,rtsp-methods,ssl-cert`.
   - Etapa 4 (Banner grabbing sin fuerza bruta): usar `curl -skL` y comprobación pasiva en `/onvif/device_service`, `/doc/page/login.asp`, `/ISAPI/System/deviceInfo`, `/cgi-bin/magicBox.cgi?action=getSystemInfo`, más `OPTIONS` RTSP en puertos `554/5554/8554`.
   - Etapa 5 (`ffuf` compacto con rate-limit `-rate 15 -t 5 -ac` y wordlist pequeña ~23 rutas típicas de cámaras/NVR, solo sobre hosts web sospechosos o si se omite con `--skip-ffuf`).
   - Etapa 6: Generar `INFORME_AUDITORIA_CAMARAS.md` clasificando dispositivos como `PROBABLE CAMARA / NVR` u `Otro host`, destacando riesgos reales observados (Telnet/FTP, RTSP/ONVIF abiertos en Wi-Fi, HTTP sin TLS, puertos NVR expuestos) y recomendaciones listas para entregar a TI (VLAN CCTV aislada, acceso vía NVR/VPN, TLS, hardening).
5. Dame primero los comandos de instalación y la prueba `--dry-run`, espera mi salida antes de ejecutar el escaneo real, y luego ayúdame a interpretar el informe generado para redactar el reporte a TI.
```

---

## PARTE 3 — PROMPT 2 para Claude (Desplegar Nodo ZTNA + VPN WireGuard + Firewall DNS en Ubuntu Server en la Oficina)

> Copia y pega TODO el bloque siguiente a Claude **después** de hablar con TI y tener las respuestas de la Parte 1:

```text
Actúa como ingeniero de sistemas Linux, redes y ciberseguridad.
En mi empresa queremos implementar un nodo de acceso remoto seguro (ZTNA + VPN WireGuard con NetBird + Firewall DNS con AdGuard Home + logs de auditoría) para que los empleados remotos se conecten con identidad verificada, hereden las restricciones y filtrado de red de la oficina y queden auditados.

Este es el contexto que me entregó TI en la oficina (COMPLETAR ANTES DE ENVIAR):
- Firewall/Router actual en la oficina: [ej. FortiGate / Mikrotik / UniFi / router ISP / otro]
- Restricciones actuales del Wi-Fi que debemos replicar: [ej. bloqueo de sitios/categorías, DNS, proxy, acceso a servidores internos]
- Subred(es) de la oficina (CIDR) a las que necesitan acceder los remotos: [ej. 192.168.10.0/24]
- Ancho de banda de subida (upload) en la oficina y si hay IP pública fija o CGNAT: [ej. 300 Mbps simétricos / CGNAT]
- Servidor disponible para Ubuntu Server 24.04 LTS: [ej. VM en Proxmox/Hyper-V/KVM o PC físico con IP fija]
- Cantidad aproximada de usuarios remotos y proveedor de correo/SSO: [ej. 10 usuarios con Google Workspace / Microsoft 365]

Con base en ese contexto, ayúdame paso a paso a evaluar si conviene usar modo Exit Node (Full-Tunnel 0.0.0.0/0) o Subnet Router + DNS filtrado (Split-Tunnel) e integrarlo con el firewall existente, y luego genera un script Bash idempotente (`desplegar_nodo.sh`) para Ubuntu Server 24.04 LTS usando exclusivamente clientes y paquetes oficiales (sin programar apps VPN desde cero).

Requisitos técnicos obligatorios que DEBE cumplir el script y la configuración:
1. Preparar red e IP Forwarding permanente (`net.ipv4.ip_forward = 1` y `net.ipv6.conf.all.forwarding = 1` en `/etc/sysctl.d/`).
2. Instalar el cliente/peer oficial de NetBird desde su repositorio APT oficial (`https://pkgs.netbird.io/debian`).
3. Liberar el puerto 53 en `systemd-resolved` (`/etc/systemd/resolved.conf.d/adguardhome.conf` con `DNSStubListener=no` y `DNS=1.1.1.1 9.9.9.9` temporal para NO romper la resolución DNS durante la instalación) e instalar AdGuard Home con el script oficial.
4. Evitar el conflicto conocido de NetBird ocupando el puerto 53 sobre la IP VPN (`100.x.y.z`): al levantar NetBird en el servidor Ubuntu, usar `sudo netbird up --disable-dns --dns-resolver-address 127.0.0.1:5053` y verificar con `ss -tulnp | grep ":53 "` que sea `AdGuardHome` quien escuche en `:53` (no `netbird`).
5. Configurar base de monitoreo y firewall: `journald` persistente, `rsyslog`, `auditd`, `DEFAULT_FORWARD_POLICY="ACCEPT"` en `/etc/default/ufw`, reglas UFW seguras (permitiendo `22/tcp` primero, `53/tcp+udp`, `3000/tcp` inicial, `80/tcp`, `443/tcp`, `51820/udp`) y un script `/usr/local/bin/estado_nodo.sh`.
6. Manejo robusto de errores en `desplegar_nodo.sh`:
   - Registrar todo en `/var/log/despliegue_nodo.log` (ruta configurable vía `LOG_FILE`).
   - Si falla cualquier etapa, mostrar un BANNER BIEN GRANDE en rojo/mayúsculas con el paso fallido, código de salida, últimas 20 líneas del error y la ruta exacta del log para remediarlo e incorporarlo al script.
   - Al final mostrar un resumen claro de "PASO A PASO: LO QUE SE HIZO CON ÉXITO" y "LO QUE FALTA / PENDIENTE".
7. Indicarme al final los pasos exactos en el panel de NetBird (desactivar Login Expiration en el peer servidor, configurar Exit Node o Subnet Route, y agregar la IP NetBird `100.x.y.z:53` en DNS Nameservers para el grupo correspondiente —sin tocar a mano el DNS de Windows—) y cómo verificar la conexión y filtrado desde un cliente Windows con la app oficial de NetBird.
```

---

## PARTE 4 — Recordatorio rápido de tus scripts locales ya listos en Kali

Ya tienes ambos scripts validados en `/home/dhamit/.gemini/antigravity/scratch/ubuntu-nodo/`:
- `desplegar_nodo.sh` (despliegue automatizado Ubuntu Server + NetBird + AdGuard Home + logs + UFW)
- `auditar_camaras_red.sh` (auditoría defensiva automática de cámaras compatible con Linux nativo y Ubuntu en WSL 2)
