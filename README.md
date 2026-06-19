# Respuesta a Incidentes en Vivo (Live Incident Response)
## Descripción

Proyecto práctico de **Respuesta a Incidentes en Vivo (Live Incident Response)** realizado sobre un servidor GNU/Linux comprometido, aplicando la metodología **NIST SP 800-61 Rev. 2** para identificar, contener, erradicar y recuperar un sistema afectado por actividades maliciosas.

## Objetivo

Investigar un incidente de seguridad en un servidor Linux en producción sin interrumpir los servicios críticos, utilizando técnicas de análisis forense en vivo para identificar la causa del compromiso y aplicar medidas de mitigación.

## Escenario

Durante las actividades de monitoreo se detectó tráfico de red sospechoso y un consumo inusual de recursos del sistema. La investigación permitió identificar:

* Creación de un usuario no autorizado.
* Persistencia mediante tareas programadas (Cron).
* Exfiltración automatizada de información sensible.
* Procesos ejecutándose con privilegios elevados.
* Evidencias de actividad maliciosa en registros del sistema.

## Actividades Realizadas

### Auditoría de Usuarios e Identidades

* Revisión de `/etc/passwd`.
* Identificación de cuentas sospechosas.
* Verificación de privilegios y shells asignadas.

### Análisis de Persistencia

* Auditoría de tareas programadas en `/etc/cron.d`.
* Identificación de scripts maliciosos ejecutados como `root`.
* Análisis de mecanismos de persistencia.

### Análisis de Procesos y Recursos

Utilización de herramientas como:

* `top`
* `htop`
* `ps aux`
* `pstree`

para identificar procesos sospechosos y consumo anómalo de recursos.

### Análisis de Red

* Inspección de puertos y servicios activos.
* Identificación de conexiones establecidas hacia direcciones externas.
* Detección de actividad de exfiltración de datos.

Herramientas utilizadas:

* `ss`
* `netstat`

### Análisis de Logs

Revisión de evidencias en:

* `.bash_history`
* `/var/log/auth.log`
* `journalctl`

para reconstruir las acciones realizadas por el atacante.

## Respuesta al Incidente

### Contención

* Bloqueo de comunicaciones maliciosas mediante reglas de firewall (`iptables`).
* Interrupción de la exfiltración de información.

### Erradicación

* Eliminación de mecanismos de persistencia.
* Aislamiento forense de archivos maliciosos en cuarentena.
* Preservación de evidencias para análisis posterior.

### Recuperación

* Bloqueo de cuentas comprometidas.
* Fortalecimiento de credenciales.
* Verificación de la integridad operativa del sistema.

## Recomendaciones de Hardening

* Deshabilitar la autenticación SSH mediante contraseña.
* Implementar autenticación basada en claves.
* Eliminar servicios inseguros y obsoletos.
* Implementar HTTPS/TLS para las aplicaciones web.
* Desplegar soluciones SIEM/EDR para monitoreo continuo.
* Implementar monitoreo de integridad de archivos críticos.

## Herramientas Utilizadas

* Linux
* Cron
* SSH
* iptables
* netstat
* ss
* top
* htop
* ps
* pstree
* journalctl

## Competencias Demostradas

* Respuesta a Incidentes
* Análisis Forense Digital
* Administración de Sistemas Linux
* Threat Hunting
* Análisis de Logs
* Análisis de Red
* Detección de Persistencia
* Hardening de Sistemas
* Metodología NIST SP 800-61

## Autor

**César Sandino**

