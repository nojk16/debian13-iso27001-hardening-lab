# Alcance y Evaluación de Riesgos (ISO/IEC 27001:2022)

## 1. Alcance del SGSI (Cláusula 4.3)

Este laboratorio aplica sobre un servidor **Debian 13 de manera gráfica que aloja:
- Servicio de administración remota **SSH**.
- Servidor web/API **Nginx**.
- Motor de monitoreo y respuesta automatizada **J_ThreatGuard** (Python).

Controles físicos de centro de datos (Anexo A.7) por tratarse de una máquina virtual en entorno de laboratorio.

## 2. Matriz Inicial de Riesgos (Cláusula 6.1.2)

| ID | Activo | Amenaza / Vulnerabilidad | Nivel Inicial | Tratamiento | Control Anexo A |
| :--- | :--- | :--- | :--- | :--- | :--- |
| R-01 | Servidor SSH | Fuerza bruta o acceso con `root` / contraseña débil | **Crítico** | Mitigar | A.8.3 (Restricción de acceso) |
| R-02 | Servicios de red | Puertos expuestos innecesariamente | **Alto** | Mitigar | A.8.20 (Seguridad de redes) |
| R-03 | Tráfico Web (Nginx) | Interceptación de datos en texto plano (HTTP) | **Alto** | Mitigar | A.8.24 (Uso de criptografía) |
| R-04 | Sistema Operativo | Software desactualizado con CVEs conocidos | **Medio** | Mitigar | A.8.9 (Gestión de configuración) |
| R-05 | Registros (Logs) | Detección tardía de intrusiones o fallos | **Alto** | Mitigar | A.8.15 (Registros) + `J_ThreatGuard` |
