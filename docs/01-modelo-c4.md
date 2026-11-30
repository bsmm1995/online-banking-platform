<div class="wide first">

# 01. Modelo C4

## Nivel 1: contexto

![Diagrama de contexto](../c4/diagramas/01-contexto.png)

Muestra quién usa la plataforma y con qué sistemas habla. Actores: **prospecto** (abre su cuenta desde la app), **cliente** (consulta, transfiere y paga desde la web o la app) y **empleado de BP** (revisa onboardings y auditoría). Sistemas de BP: **Core Bancario**, fuente de verdad de clientes, cuentas y movimientos, y **Sistema de Datos Extendidos**. Terceros: BCE (Red de Pagos Instantáneos y SPI), proveedor de biometría, Registro Civil, listas de lavado de activos, proveedores de mensajería, Play Integrity / App Attest y Microsoft Entra ID para empleados. El modelo completo se puede navegar en IcePanel: https://s.icepanel.io/8it5iVKhNeTy2G/qBcE.

</div>

<div class="wide">

## Nivel 2: contenedores

![Diagrama de contenedores](../c4/diagramas/02-contenedores.png)

</div>

Cómo leerlo, de arriba hacia abajo:

1. **Canales:** App Móvil (Flutter), Banca Web (Angular) y Consola de Backoffice (Angular).
2. **Entrada y seguridad:** CloudFront con WAF (Borde), API Gateway Público para clientes, API Gateway Privado para el backoffice (solo red del banco) y el Servidor de Identidad, que es el producto OAuth 2.0 de BP. El Autorizador de Atestación (Lambda) confirma que el login móvil viene de la app original.
3. **BFF Web y BFF Móvil:** uno por canal; arman cada pantalla llamando a los servicios.
4. **Servicios de dominio:** Clientes, Movimientos, Transferencias y Onboarding, más el Adaptador Core, que traduce el modelo del core, y el Conector de Pagos BCE.
5. **Servicios transversales:** Notificaciones, Auditoría, Motor Antifraude y CDC del Core, que convierte los cambios del core en eventos.
6. **Datos y mensajería:** cada servicio que guarda estado tiene su propia base (Aurora o DynamoDB), caché Valkey, S3 para evidencias y auditoría, EventBridge como bus de eventos y una cola SQS por consumidor.

Cada conexión indica su protocolo: HTTPS con pinning desde la app, mTLS entre servicios, ISO 20022 hacia el BCE y Direct Connect hacia el core.

<div class="wide">

## Nivel 3: componentes

### BFF Móvil

![Componentes del BFF Móvil](../c4/diagramas/03-componentes-bff-movil.png)

Cada solicitud pasa por el **Validador de Token** (firma y prueba de posesión del dispositivo), el **Verificador de Atestación** (app original) y la **Política de Step-up** (confirmación reforzada para transferir). Luego el **Orquestador de Vistas** llama en paralelo a los servicios con clientes generados desde OpenAPI, protegidos con circuit breaker y timeout, y el **Emisor de Auditoría** publica cada acción. Patrones: BFF, Circuit Breaker, Bulkhead y Publish-Subscribe.

</div>

<div class="wide">

### BFF Web

![Componentes del BFF Web](../c4/diagramas/03-componentes-bff-web.png)

Además de orquestar como el BFF Móvil, hace el login web. El **Controlador de Login** recibe la credencial cifrada y la reenvía al Servidor de Identidad sin poder leerla; el **Cliente OAuth** obtiene los tokens y el **Gestor de Sesión** los guarda en la caché. El navegador solo recibe una cookie segura (`HttpOnly`) y la **Protección CSRF** valida cada operación. Patrones: BFF y Token Handler.

</div>

<div class="wide">

### Servicio de Transferencias

![Componentes del Servicio de Transferencias](../c4/diagramas/03-componentes-transferencias.png)

El **Guardián de Idempotencia** devuelve la misma respuesta si llega un reintento con la misma `Idempotency-Key`. **Iniciar Transferencia** valida y consulta al Motor Antifraude. El **Orquestador de Saga** debita por el **Adaptador Ledger**, elige el riel con el **Router de Rieles** y, si el pago es rechazado, hace el reverso. El estado y sus eventos se guardan juntos (outbox) y el **Publicador Outbox** los envía al bus. Patrones: Saga, Idempotencia, Outbox y Strategy.

</div>

<div class="wide">

### Servicio de Clientes con caché

![Componentes del Servicio de Clientes](../c4/diagramas/03-componentes-clientes-cache.png)

Es la solución para los clientes frecuentes. El **Repositorio con Caché** envuelve al repositorio normal (Decorator): busca primero en Valkey y, si no está, consulta al core y al sistema de datos extendidos y guarda el resultado con un tiempo de vida (Cache-Aside). El **Invalidador de Caché** borra la entrada cuando el core avisa que el cliente cambió. El saldo nunca se guarda en caché.

</div>

<div class="wide">

### Servicio de Auditoría

![Componentes del Servicio de Auditoría](../c4/diagramas/03-componentes-auditoria.png)

El **Consumidor** lee de su cola cada acción del cliente (quién, qué, cuándo, desde qué dispositivo y con qué resultado). El **Encadenador de Hash** agrega a cada registro el hash del anterior y el **Escritor Append-only** solo inserta, nunca actualiza ni borra. El **Archivador WORM** guarda lotes en S3 Object Lock y el **Verificador de Integridad** recalcula la cadena y alerta si algo fue alterado.

</div>

<div class="wide">

## Infraestructura AWS

![Infraestructura AWS](../infra/infraestructura-aws.png)

Región principal us-east-1 con tres zonas de disponibilidad y región de recuperación us-east-2 con la misma topología a capacidad mínima. Los BFF y servicios corren en EKS dentro de subredes privadas; la conexión con el data center del banco es por Direct Connect. El CDC del core usa AWS DMS, Kinesis y EventBridge Pipes para llevar los cambios al bus de eventos.

</div>
