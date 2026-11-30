# 04. Datos, auditoría y caché

## Principios

1. **El core es la fuente de verdad** de clientes, cuentas, saldos y movimientos. La plataforma lo consulta o recibe sus cambios como eventos; no copia ni corrige esos datos.
2. **Cada servicio que guarda datos tiene su propia base.** Si otro servicio necesita esos datos, los pide por API o se suscribe a sus eventos.
3. **Solo el Adaptador Core habla con el core.**
4. **El dominio accede a los datos por interfaces (repositorios)**, así que agregar caché o cambiar de motor no cambia el dominio.
5. **Los cambios de esquema se versionan con Liquibase**, nunca se generan automáticamente.

## Dónde vive cada dato

| Dato | Dueño | Almacén |
|---|---|---|
| Clientes, cuentas, saldos y movimientos | Core Bancario | Base del core, accedida solo por el Adaptador Core |
| Datos extendidos del cliente | Sistema de Datos Extendidos | Su propia base, consultada por API cuando la pantalla lo pide |
| Perfil de clientes frecuentes y últimos movimientos | Clientes y Movimientos | Caché ElastiCache Valkey |
| Estado de transferencias, idempotencia y outbox | Transferencias | Aurora PostgreSQL |
| Solicitudes de onboarding y consentimientos | Onboarding | Aurora PostgreSQL |
| Evidencias KYC | Onboarding | S3 cifrado |
| Auditoría | Auditoría | Aurora de solo inserción y archivo en S3 Object Lock |
| Preferencias y envíos de notificaciones | Notificaciones | DynamoDB |
| Sesiones web | BFF Web | Caché Valkey |
| Llaves de cifrado por cliente | Seguridad (librería común de cifrado) | DynamoDB replicada a us-east-2, separada de los datos |

## Auditoría

Cada acción del cliente, y cada acción de los empleados en el backoffice (incluida cada consulta a los datos de un cliente), se publica como evento: quién, qué, cuándo, desde qué dispositivo y con qué resultado. El Servicio de Auditoría la recibe por su cola y:

- la guarda en una base **de solo inserción** (sin `UPDATE` ni `DELETE`);
- agrega a cada registro el **hash del registro anterior**, así que alterar uno rompe la cadena y se detecta;
- archiva lotes en **S3 Object Lock**, que impide modificar o borrar incluso a un administrador;
- se consulta solo en modo lectura desde el backoffice.

Patrones: Publish-Subscribe, encadenamiento de hashes y almacenamiento WORM.

## Persistencia para clientes frecuentes

Se combinan dos patrones de diseño:

- **Cache-Aside:** el servicio busca primero en la caché; si no está, consulta al core y guarda el resultado con un tiempo de vida. Si la caché falla, el servicio sigue leyendo del origen.
- **Decorator:** la caché envuelve al repositorio normal, así que el caso de uso no sabe que existe.

La caché usa la política **LFU**, que mantiene en memoria a los clientes que más consultan. Cuando el core avisa que un cliente cambió (CDC), su entrada se borra. **El saldo nunca se guarda en caché**: siempre se consulta en línea.

## Consulta de movimientos

Es la consulta más frecuente. Se pagina por cursor (fecha y secuencia) en lugar de `OFFSET`, para que el rendimiento no se degrade en historiales largos. La primera página se guarda en caché unos minutos y se invalida cuando llega un movimiento nuevo.

## Protección de los datos

- Todo se cifra en reposo con llaves KMS del banco. Los datos personales (identificación, nombres, contacto, dispositivo e IP) se cifran además a nivel de campo con una llave propia de cada cliente.
- Las credenciales de base de datos se rotan con Secrets Manager; los servicios no tienen claves fijas.
- Los logs técnicos no guardan datos personales: se enmascaran antes de escribirse.
- Desarrollo y pruebas usan datos sintéticos o anonimizados, nunca copias de producción.
- El backoffice muestra los datos enmascarados; ver un dato completo requiere un permiso específico y queda en la auditoría.

## Eliminación criptográfica

La auditoría no se puede modificar, el archivo WORM no se puede borrar y los respaldos son inmutables, así que borrar físicamente los datos de un cliente no es posible. Para cumplir el derecho de eliminación de la LOPDP se usa eliminación criptográfica (crypto-shredding) con cifrado de sobre (envelope encryption):

- **Llave maestra:** una llave KMS del banco por dominio, que nunca sale de KMS.
- **Llave por cliente:** cada cliente tiene una llave de datos (DEK) generada por KMS. Se guarda cifrada con la llave maestra en un almacén de llaves separado de los datos.
- **Cifrado:** los servicios cifran los campos personales con la llave del cliente, también en la auditoría. El hash encadenado se calcula sobre el dato cifrado, así que la cadena sigue siendo válida después de un borrado.
- **Lectura:** el servicio pide a KMS descifrar la llave del cliente; cada uso queda registrado en CloudTrail.
- **Borrado:** se destruye la llave del cliente. Lo que quede en las bases, el archivo WORM, los respaldos, la región de DR y la copia fuera de AWS se vuelve ilegible.

No se crea una llave KMS por cliente: con cientos de miles de clientes sería caro y KMS obliga a esperar de 7 a 30 días para destruir una llave. El almacén de llaves (DynamoDB replicada a us-east-2) guarda respaldos solo por 35 días, para que una llave destruida no sobreviva en un respaldo; el borrado se confirma al cliente al vencer ese plazo. Los datos del core quedan fuera de este mecanismo y se borran con el proceso del banco.

## Retención y borrado

Cada dato se guarda solo el tiempo necesario:

| Dato | Cuánto se guarda | Al vencer el plazo |
|---|---|---|
| Transferencias y auditoría | 10 años, como exige la normativa de prevención de lavado de activos | Se destruye la llave del cliente |
| Evidencias KYC y consentimientos | Mientras sea cliente y 10 años después | Se destruye la llave del cliente |
| Onboardings no terminados | 90 días | Se borran |
| Caché y sesiones | Minutos u horas (tiempo de vida) | Expiran solas |
| Logs técnicos | 1 año | Se borran; no tienen datos personales |

Si un cliente pide el borrado antes de esos plazos, se elimina de inmediato lo que no hay obligación de conservar (preferencias, marketing, onboardings sin terminar) y el resto se bloquea para cualquier uso que no sea el legal hasta que venza el plazo, como permite la LOPDP.
