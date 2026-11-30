# 02. Decisiones y justificaciones

## Integración

El reto plantea una capa de integración con un API Gateway que consume los servicios de clientes, movimientos y transferencias según el tipo de transacción. La separé en dos piezas:

- **API Gateway** para lo transversal: límites de tráfico, validación de tokens y del contrato, y conexión privada hacia los servicios. Hay uno público para clientes y uno privado para el backoffice, que solo se alcanza desde la red del banco.
- **Un BFF por canal** (web y móvil) para orquestar: cada canal recibe respuestas armadas para sus pantallas y la lógica de negocio no queda en el gateway.

Además de los tres servicios del reto agregué Onboarding, Notificaciones, Auditoría, Motor Antifraude, un **Adaptador Core** (capa anticorrupción: el modelo del core no se filtra al resto) y un **Conector de Pagos BCE**. Los servicios se hablan por REST con contratos OpenAPI cuando necesitan respuesta inmediata, y por eventos (EventBridge con una cola SQS por consumidor) cuando no: notificaciones, auditoría e invalidación de caché.

Todo el backend es Java 25 con arquitectura hexagonal: si cambia el core o un proveedor, se cambia un adaptador y no el dominio.

## Transferencias

Una transferencia interbancaria pasa por el core y por el BCE, y no hay una transacción que abarque a ambos. Por eso uso una **saga orquestada**: el servicio registra cada paso y, si el BCE rechaza el pago después del débito, hace un reverso. El caso que más me preocupa es el timeout: si el BCE no responde, no se puede reversar a ciegas porque el dinero pudo haber salido. Ahí la transferencia queda "en verificación", el conector consulta el estado de la orden y, si sigue sin respuesta, la conciliación del día decide. Cada solicitud lleva una `Idempotency-Key` para que un reintento no debite dos veces, y el estado y su evento se guardan en la misma transacción (outbox) para no perder eventos. Un **Router de Rieles** (patrón Strategy) decide si la transferencia va por el core (propias), por la Red de Pagos Instantáneos del BCE (inmediatas) o por el SPI (diferidas).

![Transferencia interbancaria con saga](../diagramas/secuencias/03-transferencia-saga.png)

## Notificaciones

Push (FCM y APNs) y correo (Amazon SES) como canales principales, y SMS como respaldo si el push no llega. Los avisos salen **de los cambios en la base del core** (CDC), no de la app, para notificar también los movimientos de cajero y ventanilla, como exige la norma. Los mensajes no llevan el número de cuenta completo ni el saldo: solo el monto, los últimos dígitos de la cuenta y la fecha.

## Integración con servicios externos

| Sistema externo | Quién se conecta | Protocolo | Protección ante fallas |
|---|---|---|---|
| Core Bancario | Adaptador Core | REST por Direct Connect, mTLS | Circuit breaker, timeout y bulkhead; capa anticorrupción |
| Sistema de Datos Extendidos | Servicio de Clientes | REST por Direct Connect, mTLS | Solo se consulta cuando la pantalla lo pide; caché |
| BCE: Red de Pagos Instantáneos y SPI | Conector de Pagos BCE | ISO 20022 y archivo SPI1, mTLS | Cola FIFO, reintentos idempotentes, reverso y conciliación diaria |
| Proveedor de biometría | App (SDK) y Servicio de Onboarding | HTTPS | Adaptador intercambiable; revisión manual si falla |
| Registro Civil y listas de lavado de activos | Servicio de Onboarding | HTTPS por NAT Gateway | Reintentos; el onboarding queda en espera, no se pierde |
| Push (FCM y APNs), correo (SES) y SMS | Servicio de Notificaciones | HTTPS | Cola con DLQ; SMS como respaldo si el push no llega |
| Play Integrity y App Attest | BFF Móvil y Autorizador de Atestación | HTTPS | Sin atestación válida no se permite login ni operaciones |
| Microsoft Entra ID | Consola Backoffice y API Gateway Privado | OpenID Connect | Validación local de tokens con llaves públicas (JWKS) |

Cada integración externa vive detrás de un adaptador propio, así que cambiar de proveedor o de formato no afecta al resto de la plataforma.

## Desacoplamiento y reutilización

La arquitectura está pensada para que un componente nuevo se agregue sin modificar los existentes:

- **Eventos:** un servicio nuevo, por ejemplo uno de recomendaciones, se suscribe a los eventos que ya se publican (movimiento registrado, transferencia completada) sin cambiar a quien los publica.
- **Servicios reutilizables:** Notificaciones, Auditoría, Motor Antifraude, Adaptador Core y Conector de Pagos BCE no dependen de un canal ni de un producto, así que cualquier funcionalidad futura los usa tal como están.
- **Arquitectura hexagonal:** cada servicio tiene una sola responsabilidad y el dominio no depende de la tecnología; cambiar el core o un proveedor es cambiar un adaptador.
- **Contratos OpenAPI versionados:** un consumidor nuevo genera su cliente desde el mismo contrato, y las versiones evitan romper a los existentes.
- **Canales nuevos:** un canal adicional, como un asistente virtual o un kiosko, se agrega con su propio BFF sin tocar los servicios de dominio.
- **Rieles de pago nuevos:** se agregan como una estrategia más en el Router de Rieles.

## Matriz de decisiones

Cada decisión tiene las opciones evaluadas y dos justificaciones.

| Decisión | Elegida | Opciones evaluadas | Justificación 1 | Justificación 2 |
|---|---|---|---|---|
| Estilo | Microservicios por dominio | Monolito modular, todo en Lambda | Cada dominio cambia a su ritmo (DDD) | Una falla en Onboarding no afecta a las transferencias (aislamiento) |
| Diseño interno | Arquitectura hexagonal | Capas tradicionales | El dominio no depende del framework ni de AWS | Cambiar el core o un proveedor es cambiar un adaptador |
| Orquestación | API Gateway + BFF por canal | Orquestar en el gateway, GraphQL | Cada canal tiene pantallas y seguridad distintas (patrón BFF) | El negocio no queda en la infraestructura |
| Protocolo entre aplicaciones y servicios | REST con contratos OpenAPI | gRPC, GraphQL | Lo entienden el gateway, el WAF, las herramientas de monitoreo y cualquier equipo | Del mismo contrato se generan los clientes de web, móvil y backend |
| Producto de API Gateway | Amazon API Gateway | Kong, Apigee | Es administrado: no hay servidores que instalar ni parchar | Se integra directo con el WAF, la validación de tokens y la red privada hacia EKS |
| Acceso al core | Adaptador Core (capa anticorrupción) | Cada servicio llama al core, ESB | El modelo del core no contamina los servicios | Un solo punto con circuit breaker protege al core |
| Mensajería | EventBridge + SQS | Kafka (MSK), Amazon MQ | Cola por consumidor con reintentos: nada se pierde | Se paga por uso; con los volúmenes estimados Kafka agrega operación sin aportar. Si BP ya opera Kafka, lo reutilizaría |
| Notificaciones del core | CDC con AWS DMS | Consultar el core cada cierto tiempo | Captura movimientos de todos los canales sin tocar el core | Consultar periódicamente carga al core y llega tarde |
| Canales de notificación | Push y correo, con SMS de respaldo | Solo SMS, WhatsApp | Dos canales independientes: si uno falla, el cliente igual se entera | El push es inmediato y casi gratis; el SMS es caro y muy usado para fraude |
| Transferencias | Saga orquestada | Transacción distribuida (2PC), saga coreografiada | Core y BCE no comparten transacción; se compensa con reverso | El orquestador guarda el estado de cada paso para conciliar |
| Reintentos | `Idempotency-Key` + outbox | Confiar en que no haya reintentos | Un reintento nunca genera un segundo débito | No se pierden eventos si el servicio cae |
| Rieles de pago | Strategy | Condicionales, motor de reglas | Un riel nuevo es una clase nueva (abierto/cerrado) | Cada riel se prueba por separado |
| Base transaccional | Aurora PostgreSQL | Oracle, DynamoDB para todo | Transacciones y restricciones para saga e idempotencia | Sin licencias y con réplica a otra región en menos de 1 s |
| Clientes frecuentes | Cache-Aside + Decorator en Valkey | Read-Through, Write-Through | Si la caché falla, se lee del origen | El dominio no sabe que hay caché |
| Paginación de movimientos | Por cursor (fecha y secuencia) | OFFSET y LIMIT | El tiempo de respuesta no crece con la antigüedad del historial | No se repiten ni se saltan movimientos si llega uno nuevo mientras el cliente navega |
| Política de la caché | LFU | LRU | Conserva a los clientes que consultan seguido, no a los que entraron una sola vez | Un pico puntual, como una campaña, no expulsa a los clientes frecuentes |
| Auditoría | Solo inserción + hash encadenado + S3 Object Lock | Tabla de logs, QLDB, OpenSearch | Alterar un registro rompe la cadena y se detecta | Object Lock impide borrar incluso a un administrador |
| Flujo OAuth 2.0 | Authorization Code + PKCE, con pantallas propias del banco | Implicit, ROPC, redirigir a la página del IdP | Es el flujo que exigen OAuth 2.1 y RFC 9700; Implicit y ROPC están desaconsejados | Mantiene la práctica de la banca local: el cliente no sale de la app ni del dominio del banco |
| Protección del login móvil | Verificar la atestación de la app en el API Gateway | No verificarla en el login | El login es lo más atacado: un script no puede probar claves si no es la app original | No obliga a modificar el producto de identidad de BP |
| Sesión web | Tokens en el BFF, cookie `HttpOnly` | Tokens en el navegador | Un XSS no puede robar los tokens | Recomendación de IETF para aplicaciones en navegador |
| Ingreso diario | Passkey con huella o Face ID | Clave + SMS | Resiste phishing (FIDO2) | La biometría no sale del teléfono |
| Tokens en la app | Token ligado a una llave del teléfono (DPoP) | Token simple, certificado por cliente | Un token robado no sirve en otro dispositivo | No hay que instalar certificados en millones de teléfonos |
| Seguridad entre servicios | mTLS (cada servicio con su certificado) | Red interna sin cifrar | Cada servicio demuestra quién es antes de hablar con otro | Si alguien entra a la red, no puede leer el tráfico ni hacerse pasar por un servicio |
| Biometría de onboarding | Proveedor certificado | Desarrollo propio | Prueba de vida certificada ISO 30107-3 | Evidencia auditable ante la UAFE |
| Frontend | Angular + Flutter | React + React Native | Estructura y seguridad integradas | Flutter: un código, interfaz igual en Android e iOS |
| Nube | AWS us-east-1 + us-east-2 | Azure, on-premise | Servicios administrados para HA, DR y eventos | Menor costo y buen enlace con Ecuador |
| Cómputo | EKS | ECS Fargate, Lambda | Kubernetes es portable y se autorrepara | Tráfico constante: más barato que pagar por invocación |
| Framework del backend | Spring Boot 4 con WebFlux; Quarkus nativo en Notificaciones y Auditoría | Spring MVC, Go | WebFlux atiende muchas llamadas en paralelo con pocos hilos, que es el trabajo de los BFF | Quarkus nativo arranca en milisegundos y usa poca memoria en servicios que escalan con el tamaño de las colas |
| Gestión de la infraestructura | Terraform y Argo CD (todo como código en Git) | Cambios manuales, CloudFormation | Cada entorno, incluida la región de DR, se crea igual desde código revisado | Los cambios manuales se revierten solos y Git queda como evidencia para auditoría |
| Recuperación | DR por niveles de criticidad | Activo-activo, todo en warm standby | El RTO y RPO salen del impacto de negocio | El costo es proporcional a la criticidad |
| Observabilidad | OpenTelemetry | Agentes propietarios | Estándar abierto, sin atarse a un proveedor | Una transferencia se sigue de la app al BCE |
| Borrado de datos personales | Eliminación criptográfica con una llave por cliente | Borrado físico, una llave KMS por cliente | Funciona aunque la auditoría, el archivo WORM y los respaldos no se puedan modificar | Una llave de datos por cliente cuesta casi nada y se destruye al instante; una llave KMS por cliente es cara y tarda de 7 a 30 días |

## Tecnologías y versiones

| Capa | Tecnología |
|---|---|
| Backend | Java 25 LTS; Spring Boot 4 con WebFlux en BFF y dominio; Quarkus en modo nativo para Notificaciones y Auditoría |
| Web | Angular 22, PrimeNG |
| Móvil | Flutter 3.x |
| Datos | Aurora PostgreSQL, ElastiCache Valkey, DynamoDB, S3 |
| Integración | Amazon API Gateway, EventBridge, SQS, AWS DMS |
| Infraestructura | EKS, Terraform, Argo CD |

La regla es usar la última versión LTS o estable al iniciar el proyecto.
