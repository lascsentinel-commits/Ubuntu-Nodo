# 🌐 Ubuntu-Nodo · Arquitectura ZTNA (NetBird + AdGuard Home DNS) & Auditoría Red Local

> **Nota de publicación:** Este repositorio público documenta la **arquitectura, automatización y guías reproducibles** del nodo ZTNA + auditoría de red local. Los scripts ejecutables de despliegue se mantienen aparte en el repositorio privado `Ubuntu-Nodo-Private`.

## 🧩 Qué hace y cómo automatizamos el proceso

1. **Aprovisionamiento automatizado del nodo KVM (`Ubuntu Server` con `cloud-init`):**
   - Crea una máquina virtual aislada con IP fija en puente KVM, usuario sin privilegios y firewall mínimo expuesto.
2. **Malla Zero Trust (`NetBird`) + DNS centralizado (`AdGuard Home`):**
   - El nodo corre el cliente NetBird como enrutador/exit-node o punto DNS corporativo (`100.x.x.x`) y **AdGuard Home** escuchando en el puerto DNS `53` sobre la interfaz VPN.
   - Todo dispositivo corporativo con NetBird instalado resuelve DNS a través del túnel cifrado WireGuard, logrando visibilidad de consultas por cliente y bloqueo de dominios maliciosos/telemetría sin exponer puertos al internet público.
3. **Auditoría controlada de red local desde WSL2:**
   - Inventario pasivo/controlado de cámaras IP, NVR y servicios activos en la LAN usando listas de salida verificadas y reporte estructurado en Markdown/JSON.

## 📄 Documentos incluidos
- [`PROMPT_1_ESCANEO_CAMARAS_WSL2.md`](./PROMPT_1_ESCANEO_CAMARAS_WSL2.md) — Flujo de inventario y auditoría de red local desde WSL2.
- [`PROMPT_2_ZTNA_VPN_DNS_EMPRESA.md`](./PROMPT_2_ZTNA_VPN_DNS_EMPRESA.md) — Diseño de malla NetBird + DNS AdGuard Home para equipos Windows/Linux.
- [`KIT_OFICINA_WSP_Y_PROMPTS_CLAUDE.md`](./KIT_OFICINA_WSP_Y_PROMPTS_CLAUDE.md) — Checklist operativo y prompts listos para desplegar con asistencia de IA.

---

## 🛡️ Capa de Seguridad y Mantenimiento Automatizado

Este repositorio cuenta con auditoría continua en GitHub Actions (`.github/workflows/security-scan.yml`) usando **únicamente herramientas 100% gratuitas / open-source**:

- **Detección de secretos:** `gitleaks` CLI `v8.30.1` (licencia MIT, sin cuotas ni llaves comerciales).
- **Auditoría de dependencias (CVE):** `google/osv-scanner-action` `v2.7.1` (Apache-2.0) contra la base pública OSV.
- **Análisis estático:** `Bandit`, `Ruff` (reglas de seguridad) y `ShellCheck`, además de `.github/dependabot.yml`.

> **📌 Regla obligatoria de mantenimiento:** Cada vez que se agregue una funcionalidad, módulo o mejora de seguridad, se **debe actualizar también este `README.md`** en el mismo cambio o Pull Request.

---

## 🤝 Cómo Contribuir (Humanos e IA)

¡Las mejoras de la comunidad y las propuestas asistidas por **IA** (Claude, Antigravity, Cursor, Copilot, ChatGPT) son bienvenidas mediante **Fork + Pull Request**!

- Lee la guía paso a paso en [`CONTRIBUTING.md`](./CONTRIBUTING.md).
- Nadie modifica la rama principal directamente: envía tu PR desde un Fork y el Owner lo revisará tras pasar los escáneres gratuitos de seguridad.

---

## 📜 Términos de Uso
El uso de este repositorio está sujeto a [`TERMS_OF_USE.md`](./TERMS_OF_USE.md).
