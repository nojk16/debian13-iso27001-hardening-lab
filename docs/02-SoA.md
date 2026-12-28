# Declaración de Aplicabilidad — SoA (Cláusula 6.1.3 d)

| Control Anexo A (2022) | Nombre del Control | ¿Aplica? | Estado | Justificación / Evidencia |
| :--- | :--- | :---: | :--- | :--- |
| **A.8.3** | Restricción de acceso a la información | Sí | En progreso | Endurecimiento de SSH (sin `root`, llaves SSH) y control de usuarios `sudo`. |
| **A.8.9** | Gestión de la configuración | Sí | En progreso | Actualización de paquetes, línea base de Debian 13 y respaldos en `configs/`. |
| **A.8.15** | Registros (Logging) | Sí | En progreso | Auditoría con `journalctl`/`auditd` y correlación automatizada con `J_ThreatGuard`. |
| **A.8.20** | Seguridad de las redes | Sí | En progreso | Firewall perimetral (`ufw`/`nftables`) denegando tráfico por defecto salvo puertos necesarios. |
| **A.8.24** | Uso de criptografía | Sí | En progreso | Implementación de HTTPS/TLS en Nginx para cifrar tráfico web en tránsito. |
| **A.7.1 – A.7.14** | Controles físicos | No | Excluido | Entorno virtualizado de laboratorio (sin centro de datos físico propio). |
