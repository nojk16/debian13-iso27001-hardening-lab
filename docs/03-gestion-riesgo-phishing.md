# Gestión del Riesgo de Phishing, IA y Factor Humano (Enfoque Sector Bancario)

## 1. ¿Por qué incluir Phishing en un laboratorio técnico de ISO/IEC 27001:2022?
El endurecimiento de servidores (*hardening*), los firewalls y los sistemas SIEM/IPS protegen la infraestructura tecnológica, pero **la mayoría de las brechas en banca e instituciones con datos confidenciales comienzan por el factor humano**. Comprender cómo se ejecuta una campaña autorizada de phishing, cómo medir su riesgo y qué controles reducen su impacto es indispensable para un analista de ciberseguridad o SOC.

## 2. Gravedad del riesgo en usuarios con información confidencial
A pesar de ser una técnica antigua, el phishing sigue siendo uno de los vectores de **acceso inicial** (*Initial Access*, MITRE ATT&CK `T1566`) más críticos en el sector financiero porque:
* Permite el robo directo de credenciales y sesiones activas sin explotar vulnerabilidades del servidor.
* Un solo clic en un área privilegiada (tesorería, crédito, soporte, TI o RR. HH.) puede derivar en fraude financiero, robo de datos de clientes o movimiento lateral.
* En términos de gestión de riesgos (ISO/IEC 27001 Cláusula 6.1.2), el impacto suele ser **ALTO o CRÍTICO (4–5)** sobre la confidencialidad, integridad y reputación de la entidad.

## 3. Evolución moderna: Uso de IA y suplantación al 100%
Hoy en día, los atacantes ya no dependen de correos con errores ortográficos ni plantillas genéricas. La **Inteligencia Artificial generativa** y nuevas técnicas de evasión permiten:
* **Spear Phishing hiperpersonalizado:** Redacción impecable en el tono y contexto exacto del banco, proveedor o directivo objetivo.
* **Clonación de voz (*Vishing*) y video (*Deepfakes*):** Suplantación en tiempo real de ejecutivos o compañeros para autorizar transferencias o cambios de credenciales.
* **Suplantación de portales (AiTM — *Adversary-in-the-Middle*):** Proxies inversos que clonan la página real de inicio de sesión y capturan **no solo la contraseña, sino también la cookie de sesión y el código MFA tradicional** (SMS o TOTP).
* **Evasión de filtros de correo:**
  * *Quishing* (códigos QR en lugar de enlaces de texto para evadir escáneres de URLs).
  * HTML *smuggling* y redirecciones legítimas a través de servicios en la nube confiables.
  * Dominios recién registrados con certificados HTTPS válidos y apariencia idéntica al dominio legítimo (*typosquatting* / homógrafos).

## 4. Cómo se ejecuta una campaña controlada de *Awareness* (Autorizada)
En entornos corporativos y bancarios, las pruebas de phishing **siempre** se ejecutan bajo autorización formal y nunca buscan capturar contraseñas reales:
1. **Alcance y aprobación:** Definición por escrito de grupos objetivo, fechas y exclusiones (solo dominios internos/simulados).
2. **Diseño de escenarios:** Pretextos realistas (actualización de token, alerta de acceso, factura urgente) con una *landing page* educativa en lugar de robo real de credenciales.
3. **Métricas KPI clave:**
   * **Tasa de apertura (*Open Rate*):** Nivel de exposición.
   * **Tasa de clics (*Click Rate*):** Nivel de susceptibilidad.
   * **Tasa de reporte (*Report Rate*):** El indicador más valioso — porcentaje de usuarios que notificaron al SOC o mesa de ayuda.
4. **Retroalimentación inmediata:** Capacitación corta dirigida a quienes hicieron clic y reconocimiento a quienes reportaron.

## 5. Controles ISO/IEC 27001:2022 para contrarrestarlo
La defensa efectiva combina controles técnicos, organizacionales y humanos (Defensa en Profundidad):
* **Autenticación resistente al phishing (`A.8.5`):** Adopción de **MFA basado en FIDO2 / WebAuthn** (llaves físicas o *passkeys*) para usuarios con información confidencial, neutralizando ataques AiTM.
* **Autenticación y filtrado de correo (`A.8.20` / `A.8.23`):** Implementación estricta de **SPF, DKIM y DMARC (`p=reject`)**, inspección de archivos adjuntos, sandboxing de URLs y bloqueo de dominios recién creados.
* **Mínimo privilegio y segmentación (`A.8.2` / `A.8.3`):** Limitar los permisos de cada usuario para contener el radio de explosión si una cuenta es comprometida.
* **Concientización y cultura de seguridad (`A.6.3`):** Simulaciones periódicas de phishing y entrenamiento continuo ante ingeniería social e IA.
* **Gestión de incidentes (`A.5.24` / `A.5.25`):** Botón de "Reportar Phishing" integrado en el correo y un *playbook* de respuesta rápida (revocar tokens/sesiones, restablecer contraseñas, aislar el equipo y bloquear indicadores en el SIEM/IPS).
