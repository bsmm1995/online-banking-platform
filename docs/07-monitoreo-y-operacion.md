# 07. Monitoreo y operación

## Monitoreo

Todos los servicios se instrumentan con **OpenTelemetry**, así que una transferencia se puede seguir desde la app hasta el BCE con el mismo identificador de traza.

| Qué se mide | Herramienta |
|---|---|
| Métricas (latencia, errores, colas, retraso del CDC) | Amazon Managed Prometheus |
| Trazas | AWS X-Ray |
| Logs estructurados, sin datos personales | CloudWatch Logs |
| Experiencia real del usuario | CloudWatch RUM (web) y Firebase Crashlytics (móvil) |
| Pruebas sintéticas cada minuto (login, consulta, transferencia de prueba) | CloudWatch Synthetics |
| Seguridad | GuardDuty, Security Hub, CloudTrail y WAF, enviados al SIEM del banco |
| Tableros técnicos y de negocio | Amazon Managed Grafana |

Las alertas se definen sobre **objetivos de nivel de servicio (SLO)**, para avisar cuando el cliente se ve afectado y no por cada pico de CPU:

| Recorrido | Objetivo mensual |
|---|---|
| Login exitoso | 99,9 % |
| Consulta de movimientos en menos de 800 ms | 99,5 % |
| Transferencia interbancaria confirmada en menos de 10 s | 99,5 % |
| Notificación entregada en menos de 60 s | 99 % |

## Auto-healing

| Capa | Mecanismo |
|---|---|
| Contenedores | Kubernetes reinicia los pods que fallan sus chequeos de salud. |
| Nodos | EKS y Karpenter reemplazan los nodos dañados. |
| Carga | Autoescalado por CPU, latencia y tamaño de las colas. |
| Despliegues | Despliegue canary con rollback automático si empeoran los SLO. |
| Configuración | Argo CD revierte cualquier cambio manual al estado declarado en Git. |
| Dependencias | El circuit breaker deja de llamar a un servicio caído y reintenta de forma controlada. |
| Mensajería | Reintentos y cola de errores (DLQ) con reproceso. |
| Bases de datos | Failover automático de Aurora y ElastiCache a otra zona. |

El cambio de región no es automático a propósito: lo decide una persona, para evitar que dos regiones escriban a la vez.

## Excelencia operativa

- **Infraestructura como código** con Terraform y despliegues con GitOps (Argo CD): nadie cambia producción a mano.
- **CI/CD** con pruebas y análisis de seguridad en cada cambio.
- **Cuentas AWS separadas** para desarrollo, pruebas, producción, seguridad y logs.
- **Runbooks** por alerta crítica, guardia rotativa y análisis después de cada incidente.
- **Simulacros** de caída de una zona o del core en preproducción, y de DR cada seis meses.
