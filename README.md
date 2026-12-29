# debian13-iso27001-hardening-lab
ISO/IEC 27001:2022 hardening &amp; monitoring lab on Debian 13 (CLI) with Nginx, SSH, firewall, and custom Python SIEM

## Progreso de Controles (ISO/IEC 27001:2022)
| Control | Descripción | Estado | Evidencia |
| :--- | :--- | :---: | :--- |
| **Baseline** | Reconocimiento inicial de puertos, servicios y usuarios | Completado | `evidence/00-baseline-antes.txt` |
| **A.8.9** | Gestión de configuración (eliminación de 9 servicios innecesarios) | Completado | `evidence/01-puertos-despues-hardening-a89.txt` |
| **A.8.3** | Restricción de acceso (hardening de SSH) | Completado | `evidence/02-ssh-hardening-a83.txt` |
| **A.8.24** | Uso de criptografía (Nginx con HTTPS/TLS 1.2–1.3) | Completado | `evidence/03-nginx-tls-a824.txt` |
| **A.8.20** | Seguridad de redes (Firewall `ufw`) | Pendiente | Pendiente |
| **A.8.15** | Registros y monitoreo (`J_ThreatGuard` en Python) | Pendiente | Pendiente |
