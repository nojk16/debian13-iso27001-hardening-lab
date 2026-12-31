# Debian 13 ISO/IEC 27001:2022 Hardening Lab & J_ThreatGuard v2.0

Laboratorio práctico de ciberseguridad defensiva (*Blue Team / Purple Team*) sobre **Debian 13 (CLI)** que implementa controles técnicos del **Anexo A de ISO/IEC 27001:2022**, validación mediante pruebas de ataque controladas desde **Kali Linux**, desarrollo propio de un agente SIEM/IPS en Python (**`J_ThreatGuard v2.0`**) y análisis de gestión del riesgo de **phishing en el sector bancario**.

---

## Arquitectura y Estructura del Repositorio
* `configs/` — Archivos de configuración endurecidos (SSH *drop-in* y Virtual Host HTTPS en Nginx).
* `docs/` — Alcance (Cláusula 4.3), matriz de riesgo (Cláusula 6.1.2), SoA (*Statement of Applicability*) y guía de riesgo de phishing (`03-gestion-riesgo-phishing.md`).
* `evidence/` — Evidencias técnicas en texto plano y capturas reales (`evidence/screenshots/`).
* `src/` — Código fuente de **`J_ThreatGuard v2.0`** (`j_threatguard.py`) y lista base de IoCs (`iocs.json`).

---

## Progreso de Controles (ISO/IEC 27001:2022)
| Control | Descripción | Estado | Evidencia |
| :--- | :--- | :---: | :--- |
| **Baseline** | Reconocimiento inicial de puertos, servicios y usuarios | Completado | `evidence/00-baseline-antes.txt` |
| **A.8.9** | Gestión de configuración (eliminación de 9 servicios innecesarios) | Completado | `evidence/01-puertos-despues-hardening-a89.txt` |
| **A.8.3** | Restricción de acceso (hardening de SSH) | Completado | `evidence/02-ssh-hardening-a83.txt` |
| **A.8.24** | Uso de criptografía (Nginx con HTTPS/TLS 1.2–1.3) | Completado | `evidence/03-nginx-tls-a824.txt` |
| **A.8.20** | Seguridad de redes (Firewall `ufw` con política *deny incoming*) | Completado | `evidence/04-firewall-ufw-a820.txt` |
| **A.8.15** | Registros, monitoreo y respuesta activa (`J_ThreatGuard` v2.0) | Completado | `evidence/05-monitoreo-jthreatguard-a815.txt` |
| **A.6.3 / A.8.5** | Gestión del riesgo de phishing, IA y controles en banca | Completado | `docs/03-gestion-riesgo-phishing.md` |

---

## Herramienta Propia: `J_ThreatGuard v2.0` (SIEM/IPS Ligero)
Desarrollada íntegramente en **Python 3** utilizando solo la librería estándar (sin dependencias externas pesadas), diseñada para monitorear y defender servidores Linux en tiempo real:

* **Arquitectura concurrente (3 hilos *daemon*):**
  * **Sensor de red (`tcpdump`):** Detecta escaneos TCP SYN, escaneos sigilosos (FIN/Xmas/NULL), barridos UDP, ICMP flood, sondeos a puertos críticos/OT (`23`, `445`, `3389`, `502`, `5900`) y coincidencias con IoCs externos.
  * **Sensor de host (`journalctl`):** Vigila intentos de fuerza bruta SSH (adaptado a **PAM / `keyboard-interactive` en Debian 13**), fallos de `sudo/su`, alta/modificación de usuarios, modo promiscuo, patrones de explotación web (SQLi / *Path Traversal*) y comandos de evasión defensiva.
  * **Gestor de cuarentena:** Libera automáticamente las IPs bloqueadas al cumplirse el tiempo de aislamiento (120 s).
* **Motor de *Risk Scoring* ISO/IEC 27001:** Calcula el riesgo con ventanas deslizantes (`collections.deque`) usando la fórmula **Probabilidad (1–5) × Impacto (1–5) = 1..25**.
  * `1–4`: BAJO | `5–9`: MEDIO | `10–14`: ALTO | `15–25`: CRÍTICO (dispara bloqueo automático).
* **Contención activa no destructiva (IPS):** Opera sobre una cadena dedicada de `iptables` (`J_THREATGUARD_DROP`), aislando atacantes **sin alterar las reglas de `ufw`**.
* **Mapeo MITRE ATT&CK y persistencia:** Etiqueta cada evento con su táctica y técnica (`T1046`, `T1021`, `T1110.001`, `T1071`, `T1190`, entre otras), almacena todo en **SQLite** (`/var/lib/j_threatguard/events.db`) y exporta reportes ejecutivos en **TXT** y **JSON** con `--report`.
* **Gestión CLI:** Soporta `--status`, `--unban <IP>`, `--report` y `--flush-on-exit`.

---

## Evidencia Visual (Pruebas *Purple Team*: Kali Linux → Debian 13)

### 1. Detección de escaneos de red (Nmap SYN / FIN / Puertos Críticos)
![Detección de escaneos de red](evidence/screenshots/01-jthreatguard-nmap-purple-team.png)

### 2. Detección y contención de fuerza bruta SSH (PAM en Debian 13)
![Detección de fuerza bruta SSH](evidence/screenshots/02-jthreatguard-ssh-bruteforce.png)
