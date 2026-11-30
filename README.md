# Banca por internet - BP

Propuesta para el reto técnico de Arquitecto de Soluciones de BP: una banca por internet (web y app móvil) para consultar movimientos y hacer transferencias y pagos entre cuentas propias e interbancarias, con onboarding por reconocimiento facial desde el celular.

**Documento de entrega: [BP-Arquitectura-Banca-por-Internet.pdf](BP-Arquitectura-Banca-por-Internet.pdf)**

Modelo C4 navegable en IcePanel: https://s.icepanel.io/8it5iVKhNeTy2G/qBcE

## La propuesta en pocas líneas

- **Nube:** AWS, con us-east-1 como región principal y us-east-2 para recuperación ante desastres. Los servicios corren en Kubernetes (EKS) y los datos en Aurora PostgreSQL, ElastiCache Valkey y DynamoDB.
- **Integración:** API Gateway y un BFF (backend para cada canal) que orquesta los servicios de Clientes, Movimientos y Transferencias. Se agregan Onboarding, Notificaciones, Auditoría, Antifraude, un Adaptador del Core y un Conector de Pagos BCE.
- **Transferencias:** saga con compensación e idempotencia, para que un reintento nunca debite dos veces. Salen por el core, por la Red de Pagos Instantáneos del BCE o por el SPI según el destino.
- **Autenticación:** se recomienda el flujo estándar Authorization Code con PKCE sobre el producto OAuth 2.0 de BP, que valida las credenciales y emite los tokens. Como en la banca del Ecuador, la web y la app usan sus propias pantallas de login. Los tokens quedan en el BFF para la web y ligados al dispositivo en la app, y transferir pide una confirmación reforzada.
- **Onboarding:** reconocimiento facial con prueba de vida, validación contra el Registro Civil y revisión de listas de lavado de activos. Después el cliente entra con su huella o Face ID (passkey), o con usuario y clave como respaldo.
- **Notificaciones:** push y correo, con SMS de respaldo, generadas desde los cambios del core para cubrir también cajero y ventanilla.
- **Auditoría:** base de solo inserción con hash encadenado y archivo que no se puede modificar.
- **Clientes frecuentes:** caché (Cache-Aside con Decorator) invalidada por eventos. El saldo nunca se guarda en caché.
- **Frontend:** Angular para la web y Flutter para móvil; se evaluó React y React Native.
- **Operación:** alta disponibilidad en 3 zonas, recuperación por niveles de criticidad, auto-healing, monitoreo con OpenTelemetry y un costo estimado de 8.500 a 11.400 USD al mes.

## Pendientes de validar con BP

- Que el producto de identidad permita el login desde pantallas propias (terminando en un código de autorización), passkeys y confirmación reforzada.
- Si el proveedor del core permite leer los cambios de su base de datos (CDC).
- La posición de la Superintendencia de Bancos sobre procesar datos cifrados en una región de EE. UU.
- Volúmenes reales de transacciones, para cerrar el dimensionamiento y el presupuesto.

## Diagramas

- [Contexto](c4/diagramas/01-contexto.png) · [Contenedores](c4/diagramas/02-contenedores.png)
- Componentes: [BFF Móvil](c4/diagramas/03-componentes-bff-movil.png) · [BFF Web](c4/diagramas/03-componentes-bff-web.png) · [Transferencias](c4/diagramas/03-componentes-transferencias.png) · [Clientes con caché](c4/diagramas/03-componentes-clientes-cache.png) · [Auditoría](c4/diagramas/03-componentes-auditoria.png)
- [Infraestructura AWS](infra/infraestructura-aws.png) (fuente editable: `infra/infraestructura-aws.drawio`)
- Secuencias: [Onboarding facial](diagramas/secuencias/01-onboarding-facial.png) · [Login móvil y confirmación de transferencia](diagramas/secuencias/02-login-movil-stepup.png) · [Transferencia interbancaria](diagramas/secuencias/03-transferencia-saga.png)

## Documentos

1. [Modelo C4](docs/01-modelo-c4.md)
2. [Decisiones y justificaciones](docs/02-decisiones.md)
3. [Autenticación y onboarding](docs/03-autenticacion-y-onboarding.md)
4. [Datos, auditoría y caché](docs/04-datos-auditoria-y-cache.md)
5. [Frontend web y móvil](docs/05-frontend.md)
6. [Normativa, disponibilidad y seguridad](docs/06-normativa-disponibilidad-y-seguridad.md)
7. [Monitoreo y operación](docs/07-monitoreo-y-operacion.md)
8. [Costos](docs/08-costos.md)
9. [Glosario](docs/09-glosario.md)
