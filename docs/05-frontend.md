# 05. Frontend web y móvil

## Opciones evaluadas

| | Angular + Flutter (elegida) | React + React Native |
|---|---|---|
| A favor | Angular trae estructura definida, TypeScript y protección contra XSS integrada, y es muy usado en banca. Flutter compila a nativo y se ve igual en Android e iOS. | Ecosistema y oferta de talento más grandes, y un solo lenguaje. |
| En contra | Dos lenguajes (TypeScript y Dart) y una curva de aprendizaje mayor. | Menos estructura: cada equipo decide más y es fácil perder consistencia. |

Elegí la primera porque en una banca en línea **pesan más la consistencia y la seguridad que la flexibilidad**. La desventaja de los dos lenguajes se compensa generando los clientes HTTP de ambos desde los mismos contratos OpenAPI.

## Principios comunes

- Los clientes HTTP se generan con `openapi-generator`; nadie los escribe a mano.
- Sin lógica de negocio en el cliente: límites y reglas los decide el backend.
- Errores en formato estándar Problem Details (RFC 9457, antes RFC 7807) traducidos a mensajes claros, sin detalles técnicos.
- Accesibilidad WCAG 2.2 AA.

## SPA web (Angular)

| Aspecto | Decisión |
|---|---|
| Estructura | Componentes standalone y módulos por funcionalidad con carga diferida (consultas, transferencias, pagos, perfil). |
| Estado | Signals; la mayor parte del estado vive en el servidor. |
| UI | PrimeNG y PrimeFlex. |
| Sesión | Cookie `HttpOnly` del BFF Web; la SPA no guarda tokens. |
| Seguridad | Login en una ruta aislada sin scripts de terceros, Content Security Policy estricta y token anti-CSRF. |
| Despliegue | S3 + CloudFront. |

## App móvil (Flutter)

| Aspecto | Decisión |
|---|---|
| Estructura | Clean Architecture por funcionalidad: presentación, dominio y datos. |
| Estado | BLoC: estados explícitos, fáciles de probar. |
| Login | Pantallas nativas con passkeys (huella o Face ID). |
| Llaves | La llave del dispositivo se genera en el hardware seguro del teléfono y no se puede exportar. |
| Seguridad | Certificate pinning, ofuscación, detección de root y jailbreak, y bloqueo de capturas en pantallas sensibles. |
| SDK nativos | Biometría y atestación integradas por platform channels. |
| Sin conexión | Solo lectura de la última información; nunca se encolan transferencias. |
