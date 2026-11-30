# 08. Costos

El reto indica que hay presupuesto. Aun así, **el gasto se asigna según la criticidad**: lo que mueve dinero tiene redundancia completa y lo que puede esperar se paga solo cuando se usa.

## Volumen considerado

No tengo los volúmenes de BP, así que partí de un supuesto conservador: 300.000 clientes digitales (100.000 activos al día), unos 90 millones de llamadas a la API, 1,5 millones de transferencias y 3 millones de notificaciones al mes. El diseño escala horizontalmente, así que con más clientes cambian los números de esta tabla, no la arquitectura. Lo que más crecería es EKS, Aurora y los SMS.

## Estimación mensual (AWS, us-east-1)

Es un orden de magnitud, no una cotización.

| Componente | USD/mes aprox. |
|---|---|
| EKS (9 nodos Graviton en 3 zonas) | 1.150 |
| Aurora PostgreSQL (3 clústeres) | 1.500 |
| ElastiCache Valkey | 400 |
| DynamoDB, API Gateway, EventBridge, SQS y Lambda | 590 |
| CloudFront, WAF y protección contra bots | 300 |
| CDC del core (DMS, Kinesis y Pipes) | 350 |
| Red y Direct Connect | 700 |
| Observabilidad y seguridad | 1.600 |
| Llaves, secretos, respaldos, S3 y correo | 700 |
| **Subtotal producción** | **~7.300** |
| DR en us-east-2 y copia fuera de AWS | 1.650 |
| Entornos de desarrollo, QA y staging (apagados fuera de horario) | 2.500 |
| **Total on-demand** | **~11.400** |
| **Total con Savings Plans e instancias reservadas** | **~8.500 a 9.500** |

Fuera de AWS hay que presupuestar el proveedor de biometría (costo por verificación), los SMS, el circuito de Direct Connect y las licencias de herramientas.

## Cómo se controla el costo

- **DR por niveles:** solo lo crítico paga una réplica encendida; un activo-activo costaría cerca del doble.
- **Graviton y Savings Plans** para la carga estable; los picos se cubren bajo demanda.
- **Servicios que se pagan por uso** (EventBridge, SQS, DynamoDB).
- **Caché** para clientes frecuentes: menos llamadas al core.
- **Entornos no productivos apagados** por la noche y los fines de semana.
- **Etiquetas por servicio, presupuestos con alertas** y revisión mensual del costo por transacción.
