# 06. Normativa, disponibilidad y seguridad

## Normativa

| Norma | Cómo se atiende |
|---|---|
| Ley Orgánica de Protección de Datos Personales (LOPDP) | Consentimiento por finalidad, mínimo de datos, cifrado con llaves del banco, eliminación criptográfica y contratos de encargo con cada proveedor. El detalle está en «Protección de datos personales». |
| Código Orgánico Monetario y Financiero (sigilo y reserva bancaria) | Datos cifrados, acceso con mínimo privilegio, datos enmascarados en el backoffice y auditoría de cada consulta a los datos de un cliente. |
| Superintendencia de Bancos (riesgo operativo, ciberseguridad y continuidad) | Plan de continuidad con tiempos de recuperación por nivel, pruebas de DR y monitoreo permanente. |
| Banco Central (SPI y Red de Pagos Instantáneos) | Conector dedicado con mensajería ISO 20022 y conciliación diaria. |
| Ley Orgánica de Prevención, Detección y Erradicación del Delito de Lavado de Activos y del Financiamiento de Delitos (UAFE) | Revisión de listas en el onboarding y antifraude en las transferencias. |
| Notificación de movimientos | Avisos generados desde el core para todos los canales. |
| PCI-DSS | Solo si se manejan tarjetas; el número de tarjeta nunca entra a la plataforma. |
| ISO 27001 y OWASP | Marco de gestión de seguridad y desarrollo seguro (OWASP ASVS y API Security Top 10). |

## Protección de datos personales

- **Consentimiento:** se pide por finalidad, y por separado para la biometría, que es un dato sensible, y para el marketing. El cliente lo puede retirar desde la app.
- **Derechos del titular:** acceso, rectificación, eliminación, oposición y portabilidad se piden desde la app o en una agencia y se atienden desde el backoffice dentro de los plazos de la ley. La portabilidad entrega un archivo con los datos del cliente.
- **Encargados:** AWS, el proveedor de biometría, los de mensajería y la copia en Oracle Cloud firman un contrato de encargo, y a cada uno se le envía solo lo que necesita.
- **Transferencia internacional:** las regiones de AWS y la copia en Bogotá están fuera del Ecuador. Se respalda con cláusulas contractuales, y los datos viajan y se guardan cifrados con llaves del banco. Falta confirmar la posición de la Superintendencia de Bancos sobre procesar en EE. UU.
- **Evaluación de impacto y delegado:** antes de salir a producción se hace la evaluación de impacto, porque la biometría a gran escala es un tratamiento de alto riesgo, y el banco designa a su delegado de protección de datos.
- **Vulneraciones:** el plan de respuesta a incidentes incluye notificar a la Superintendencia de Protección de Datos Personales en un máximo de 5 días, avisar a los clientes afectados y reportar a la Superintendencia de Bancos.

## Alta disponibilidad y tolerancia a fallos

- EKS, Aurora y ElastiCache se reparten en **tres zonas de disponibilidad**, con failover automático.
- Circuit breaker, timeouts y reintentos (Resilience4j) entre servicios.
- **Lo que no tiene que ser inmediato va por colas**: si Notificaciones o Auditoría se caen, los mensajes esperan y se procesan al volver.
- Dos enlaces Direct Connect y una VPN de respaldo hacia el data center del banco.

**Si se cae el core**, la plataforma no lo duplica, lo aísla: el circuit breaker responde "no disponible" de inmediato. El login sigue funcionando, el perfil y los últimos movimientos se muestran desde la caché, el saldo aparece como no disponible, las transferencias inmediatas se rechazan con un mensaje claro y las notificaciones se reanudan sin pérdida cuando el core vuelve.

## Recuperación ante desastres (DR)

No todos los servicios necesitan recuperarse igual de rápido, así que se dividen en niveles:

| Nivel | Servicios | Pérdida máxima de datos (RPO) | Tiempo de recuperación (RTO) | Estrategia |
|---|---|---|---|---|
| T0 | Identidad, transferencias, auditoría | Casi cero | 15 min | Réplica encendida en us-east-2 (warm standby) |
| T1 | Consultas y notificaciones | 1 min | 30 min | Réplica encendida |
| T2 | Onboarding y backoffice | 15 min | 4 h | Datos replicados, cómputo bajo demanda (pilot light) |
| T3 | Reportes | 24 h | 24 h | Restaurar desde respaldo |

Los respaldos se guardan en otra cuenta y región en bóvedas inmutables, contra ransomware, y una copia adicional va fuera de AWS (Oracle Cloud Bogotá). El cambio de región es una decisión humana con Route 53 ARC, para no tener dos regiones escribiendo a la vez, y se prueba cada seis meses.

## Seguridad

- **En tránsito:** TLS 1.3, mTLS entre servicios y con el BCE, y certificate pinning en la app.
- **En reposo:** cifrado con llaves KMS del banco, con rotación anual y separación de funciones: quien administra las llaves no puede leer los datos. Son llaves multirregión, así que la región de DR descifra sin depender de us-east-1, y la copia fuera de AWS se cifra con una llave del banco que no depende de AWS.
- **Red:** servicios en subredes privadas, políticas de red por namespace en EKS y backoffice accesible solo desde la red del banco.
- **Accesos:** mínimo privilegio, cuentas AWS separadas por entorno y empleados con Entra ID y MFA.
- **Borde:** AWS WAF con reglas OWASP y protección contra bots.
- **Pipeline:** análisis de código, dependencias e imágenes antes de cada despliegue.

## Región y latencia

AWS no tiene región en Ecuador. Elegí **us-east-1** por catálogo completo, menor costo y buena conectividad, y **us-east-2** para DR. São Paulo es más cara, y la región de Santiago de Chile es nueva: antes de usarla habría que confirmar que ofrezca todos los servicios de esta arquitectura. Para bajar la latencia: CloudFront en el borde, caché para consultas frecuentes, llamadas en paralelo en los BFF y Direct Connect hacia el core. La latencia real desde Quito y Guayaquil se mide antes de producción.
