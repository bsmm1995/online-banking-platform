# 09. Glosario

## Negocio y regulación

| Término | Significado |
|---|---|
| BCE | Banco Central del Ecuador; administra los pagos entre entidades financieras. |
| SPI | Sistema de Pagos Interbancarios del BCE; liquida por cortes durante el día. |
| Red de Pagos Instantáneos | Transferencias entre entidades en segundos, con mensajería ISO 20022. |
| ISO 20022 | Estándar de mensajes financieros; pacs.008 es la orden de pago y pacs.002 la respuesta. |
| KYC | Know Your Customer: verificar la identidad antes de abrir una cuenta. |
| UAFE | Unidad de Análisis Financiero y Económico; emite las listas locales de lavado de activos. |
| OFAC / ONU | Listas internacionales de sanciones de EE. UU. (Office of Foreign Assets Control) y de Naciones Unidas. |
| PEP | Persona Expuesta Políticamente; requiere revisión reforzada. |
| LOPDP | Ley Orgánica de Protección de Datos Personales del Ecuador. |
| PCI-DSS | Payment Card Industry Data Security Standard: norma de seguridad para datos de tarjetas. |
| ISO 27001 | Norma para gestionar la seguridad de la información. |
| ISO 30107-3 | Norma que certifica la prueba de vida contra fotos, máscaras y videos. |
| Open Finance | Apertura de datos y servicios del banco a terceros autorizados mediante APIs. |
| Encargado del tratamiento | Tercero que trata datos personales por cuenta del banco, por ejemplo AWS o el proveedor de biometría. |
| Superintendencia de Protección de Datos Personales | Autoridad de control de la LOPDP; recibe las notificaciones de vulneraciones. |

## Arquitectura y patrones

| Término | Significado |
|---|---|
| C4 | Modelo de diagramas en cuatro niveles: contexto, contenedores, componentes y código. |
| OpenAPI | Formato estándar para describir APIs REST; con él se generan los clientes. |
| BFF | Backend for Frontend: un backend por canal que arma las respuestas para sus pantallas. |
| ACL | Anti-Corruption Layer (capa anticorrupción): traduce el modelo del core para que no se filtre al resto. |
| ESB | Enterprise Service Bus: bus de integración centralizado; se descartó por concentrar lógica. |
| DDD | Domain-Driven Design: diseñar los servicios alrededor de los dominios del negocio. |
| Arquitectura hexagonal | El dominio define interfaces (puertos) y la tecnología las implementa (adaptadores). |
| Clean Architecture | Separar presentación, dominio y datos; se usa en la app móvil. |
| Saga | Secuencia de pasos con compensación: si uno falla, se deshacen los anteriores (por ejemplo, con un reverso). |
| 2PC | Two-Phase Commit: transacción distribuida en dos fases; se descartó porque el core y el BCE no la soportan. |
| Outbox | Guardar el evento en la misma transacción que el cambio de datos y publicarlo después. |
| Idempotency-Key | Identificador de la solicitud que evita ejecutar dos veces la misma operación. |
| Strategy | Patrón que encapsula variantes intercambiables; aquí, un riel de pago por clase. |
| Decorator | Patrón que envuelve un componente para agregarle comportamiento (la caché) sin cambiarlo. |
| Cache-Aside | Buscar primero en la caché y, si no está, en el origen, y guardar el resultado. |
| Circuit Breaker | Deja de llamar a un servicio que falla y reintenta de forma controlada. |
| Bulkhead | Aislar recursos por dependencia para que una falla no agote todo el servicio. |
| Publish-Subscribe | Un productor publica eventos y cada interesado se suscribe, sin conocerse entre sí. |
| CDC | Change Data Capture: leer los cambios de una base de datos y publicarlos como eventos. |
| LFU | Least Frequently Used: la caché descarta primero lo que menos se consulta. |
| WORM | Write Once, Read Many: almacenamiento que no permite modificar ni borrar. |
| DLQ | Dead Letter Queue: cola donde quedan los mensajes que fallaron después de varios reintentos. |
| Token handler | Patrón en el que el BFF guarda los tokens y el navegador solo recibe una cookie. |
| Paginación por cursor | Pedir la siguiente página desde el último registro visto, en lugar de `OFFSET`. |

## Seguridad e identidad

| Término | Significado |
|---|---|
| OAuth 2.0 / 2.1 | Estándar para autorizar el acceso con tokens; 2.1 consolida sus buenas prácticas. |
| OpenID Connect (OIDC) | Capa sobre OAuth que identifica al usuario. |
| IdP | Identity Provider: el producto que autentica y emite tokens (el Servidor de Identidad). |
| IETF / RFC | Organismo que publica los estándares de internet / documento de cada estándar (por ejemplo, RFC 9700). |
| RFC 9700 | Buenas prácticas de seguridad de OAuth 2.0; desaconseja Implicit y ROPC. |
| Authorization Code | Flujo OAuth en el que la app recibe un código de un solo uso y lo canjea por tokens. |
| PKCE | Proof Key for Code Exchange: impide que un código de autorización robado se canjee. |
| Implicit / ROPC | Flujos OAuth desaconsejados: el token viaja en la URL / la app recibe la clave del usuario (Resource Owner Password Credentials). |
| Client Credentials | Flujo OAuth entre servicios, sin usuario. |
| FAPI 2.0 | Financial-grade API: perfil de seguridad de OAuth para banca abierta. |
| DPoP | Demonstrating Proof of Possession: liga el token a una llave del dispositivo; robado, no sirve en otro equipo. |
| Passkey / FIDO2 | Credencial sin contraseña que se desbloquea con huella o rostro; FIDO2 es su estándar. |
| Step-up | Pedir una confirmación más fuerte para una operación sensible. |
| Atestación | Play Integrity (Android) y App Attest (iOS) confirman que la app es la original. |
| RASP | Runtime Application Self-Protection: protección dentro de la app contra root, jailbreak, depuración y manipulación. |
| Root / jailbreak | Quitar las protecciones del sistema operativo de Android / iOS. |
| Certificate pinning | La app solo acepta el certificado del banco, lo que evita interceptar el tráfico. |
| TLS / mTLS / HTTPS | Cifrado de las comunicaciones / TLS en el que ambos lados se identifican con certificados / HTTP sobre TLS. |
| XSS | Cross-Site Scripting: inyectar scripts maliciosos en una página web. |
| CSRF | Cross-Site Request Forgery: hacer que el navegador envíe una solicitud que el usuario no pidió. |
| OWASP / ASVS | Comunidad de seguridad de aplicaciones / su estándar de verificación (Application Security Verification Standard). |
| WAF | Web Application Firewall: filtra ataques web y bots antes de llegar a la aplicación. |
| SIEM | Security Information and Event Management: sistema del SOC que centraliza eventos de seguridad. |
| Keycloak | Producto de identidad de código abierto; plan alternativo al de BP. |
| Entra ID | Servicio de identidad corporativo de Microsoft, usado por los empleados. |
| Cifrado de sobre / DEK | Cifrar los datos con una llave de datos (Data Encryption Key) que a su vez se cifra con una llave maestra de KMS. |
| Eliminación criptográfica | Borrar datos destruyendo la llave que los cifra; las copias que queden se vuelven ilegibles (crypto-shredding). |

## Nube y operación

| Término | Significado |
|---|---|
| HA / DR | High Availability (alta disponibilidad) / Disaster Recovery (recuperación ante desastres). |
| RTO / RPO | Tiempo máximo para recuperar el servicio / máxima cantidad de datos que se puede perder. |
| T0 a T3 | Niveles de criticidad para DR; T0 es lo más crítico. |
| Warm standby / pilot light | DR con una réplica mínima encendida / solo con los datos replicados. |
| EKS / ECS | Kubernetes administrado de AWS / servicio de contenedores propio de AWS. |
| Karpenter | Agrega o quita nodos de EKS según la carga. |
| Graviton | Procesadores ARM de AWS, más baratos que x86. |
| API Gateway | Servicio que expone las APIs con seguridad, límites de tráfico y enrutamiento. |
| CloudFront | Red de distribución (CDN) de AWS en el borde. |
| Aurora PostgreSQL | Base relacional administrada de AWS, compatible con PostgreSQL. |
| ElastiCache Valkey | Caché en memoria administrada, compatible con Redis. |
| DynamoDB | Base NoSQL de AWS para accesos por clave. |
| S3 / Object Lock | Almacenamiento de objetos / modo que impide modificar o borrar. |
| EventBridge / SQS | Bus de eventos / colas de mensajes de AWS. |
| SES / SMS | Simple Email Service (correo) / mensajes de texto. |
| FCM / APNs | Servicios de notificaciones push de Google y de Apple. |
| DMS / Kinesis / Pipes | Captura los cambios del core / los transporta / los publica en EventBridge. |
| MSK / MQ | Kafka administrado / Amazon MQ; alternativas de mensajería descartadas. |
| QLDB | Base de datos de libro mayor de AWS, ya sin soporte. |
| KMS / Secrets Manager | Guarda las llaves de cifrado / las credenciales de los servicios, con rotación. |
| Direct Connect / VPN | Enlace dedicado / túnel cifrado por internet entre el banco y AWS. |
| Route 53 ARC | Control del cambio de región en un desastre (Application Recovery Controller). |
| Savings Plans | Descuento de AWS a cambio de comprometer un consumo por 1 o 3 años. |
| GuardDuty / Security Hub / CloudTrail | Detección de amenazas / panel de hallazgos de seguridad / registro de acciones en AWS. |
| OpenTelemetry | Estándar abierto para métricas, trazas y logs. |
| Prometheus / Grafana / X-Ray | Métricas / tableros / trazas distribuidas. |
| RUM / Synthetics / Crashlytics | Experiencia real en el navegador / pruebas automáticas periódicas / errores de la app móvil. |
| SLO | Service Level Objective: objetivo de calidad, por ejemplo 99,9 % de logins exitosos. |
| Canary | Desplegar una versión nueva a una parte pequeña del tráfico antes que a todos. |
| Terraform | Herramienta de infraestructura como código. |
| GitOps / Argo CD | Desplegar declarando el estado en Git; Argo CD lo aplica y corrige desvíos. |
| Liquibase | Herramienta para versionar los cambios de esquema de base de datos. |
| Resilience4j | Librería Java de circuit breaker, reintentos y timeouts. |

## Frontend y backend

| Término | Significado |
|---|---|
| WebFlux | Módulo reactivo de Spring: atiende muchas solicitudes con pocos hilos. |
| Quarkus (nativo) | Framework Java que compila a ejecutable nativo: arranca en milisegundos y usa poca memoria. |
| Signals | Mecanismo de Angular para manejar el estado de la pantalla. |
| PrimeNG / PrimeFlex | Librerías de componentes y estilos para Angular. |
| BLoC | Patrón de Flutter con eventos y estados explícitos. |
| Platform channels | Puente de Flutter para usar código nativo de Android e iOS. |
| WCAG | Web Content Accessibility Guidelines: pautas de accesibilidad. |
| RFC 9457 (antes 7807) | Formato estándar para devolver errores en una API (Problem Details). |
