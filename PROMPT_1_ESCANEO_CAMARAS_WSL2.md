# PROMPT 1 — Auditoría Defensiva de Cámaras IP / NVR (desde Ubuntu en WSL 2 ya instalado)

> Copia y pega el bloque completo en Claude cuando estés conectado al Wi-Fi autorizado de la oficina (y con autorización escrita de TI/Gerencia bajo la Ley N° 21.459).

```text
Actúa como ingeniero de ciberseguridad defensiva y sistemas Linux trabajando sobre Ubuntu en WSL 2 (Windows 11).

CONTEXTO ACTUAL:
- En este laptop Windows de la oficina YA tengo Ubuntu instalado y configurado en WSL 2, y ya he hecho pruebas de escaneo desde ahí.
- Estoy conectado a la red Wi-Fi de la empresa y cuento con autorización de TI para hacer una auditoría defensiva NO intrusiva (sin fuerza bruta ni explotación) para comprobar si las cámaras IP / NVR / DVR están aisladas en una VLAN aparte o si son accesibles/explotables desde el Wi-Fi normal de los usuarios (incluso antes de que me den credenciales especiales).

TRABAJEMOS ESTRICTAMENTE PASO A PASO (dame cada paso, su verificación y espera mi salida):

PASO 1 — Verificación rápida de modo WSL 2 y herramientas:
- Revisa si mi Ubuntu WSL 2 está corriendo en modo NAT (donde `ip` ve una IP virtual `172.x`) o en modo `Mirrored`, y verifica/instala únicamente las herramientas que falten: `nmap`, `curl`, `python3`, `arp-scan` y `ffuf`.
- Recuérdame desconectar temporalmente cualquier VPN/Exit Node en Windows antes de escanear la LAN Wi-Fi local.

PASO 2 — Script de detección automática de segmento Wi-Fi + auditoría defensiva (`auditar_camaras_red.sh`):
Genera un script Bash autocontenido que NO asuma ninguna subred fija y que detecte automáticamente la interfaz física Wi-Fi activa, IP local, gateway y segmento CIDR real:
- Si detecta WSL 2 en modo NAT (por `/proc/version` + `powershell.exe`), debe consultar a Windows (`Get-NetRoute` + `Get-NetIPAddress`, excluyendo adaptadores virtuales/VPN como NetBird, Tailscale, WireGuard, vEthernet, WSL, VMware, VirtualBox) para obtener el adaptador Wi-Fi real y su CIDR exacto.
- Si detecta modo `Mirrored` o Linux directo, debe autodetectar desde `ip route show default` y `ip -o -f inet addr show`.
- Debe incluir `--dry-run` (solo mostrar modo, interfaz, IP, gateway, CIDR y herramientas sin enviar tráfico), `--cidr <red/pref>` (por si TI me indica una VLAN CCTV específica a probar), `--skip-ffuf` y protección `--force-large` si el segmento supera `/22` (>1024 hosts).

El script debe ejecutar estas 6 etapas no intrusivas:
1. Descubrimiento Capa 2 (MAC + fabricante OUI): usar `arp-scan` en modo Mirrored; o en WSL 2 NAT hacer primero sweep `nmap -sn -n` y leer los vecinos de la interfaz Wi-Fi desde Windows (`Get-NetNeighbor`) cruzando los OUI con `/usr/share/nmap/nmap-mac-prefixes`.
2. Sonda ONVIF WS-Discovery (UDP 3702 multicast `239.255.255.250`): lanzada desde Windows vía `powershell.exe` en modo WSL 2 NAT, o desde Python en modo Mirrored.
3. Escaneo `nmap` dirigido SOLO a los hosts vivos en puertos típicos de cámaras y NVR/DVR: `21,22,23,80,81,88,443,554,1935,3702,5000,5554,7000,8000,8001,8008,8080,8081,8443,8554,8899,9000,9001,34567,37777,37778,49152` con `--open -sV`, `-sT` en WSL 2 NAT (o `-sS` en Mirrored) y scripts `http-title,http-server-header,rtsp-methods,ssl-cert`.
4. Banner grabbing pasivo HTTP/HTTPS (`curl -skL`, más chequeo de `/onvif/device_service`, `/doc/page/login.asp`, `/ISAPI/System/deviceInfo`, `/cgi-bin/magicBox.cgi?action=getSystemInfo`) y RTSP `OPTIONS` en `554/5554/8554`.
5. Enumeración web compacta con `ffuf` (wordlist de ~23 rutas típicas de cámaras/NVR, rate-limit conservador `-rate 15 -t 5 -ac`, solo en hosts web sospechosos).
6. Reporte final legible (`INFORME_AUDITORIA_CAMARAS.md`) clasificando cada host en `PROBABLE CAMARA / NVR` u `Otro host`, marcando riesgos reales (Telnet/FTP, RTSP/ONVIF alcanzables desde el Wi-Fi, HTTP sin TLS, puertos NVR expuestos) y recomendaciones concretas para entregar a TI (VLAN CCTV aislada, acceso solo vía NVR/VPN, desactivar protocolos inseguros, hardening).

PASO 3 — Prueba `--dry-run`, ejecución e interpretación para informe a TI:
- Primero dame los comandos para probar `--dry-run` y espera mi salida antes de correr el escaneo completo.
- Cuando ejecute el escaneo y te pegue `INFORME_AUDITORIA_CAMARAS.md`, ayúdame a redactar el resumen ejecutivo y hallazgos técnicos para entregarlo a TI (distinguiendo si se detectaron cámaras desde el Wi-Fi de usuarios o si la red ya estaba bien segmentada).
```
