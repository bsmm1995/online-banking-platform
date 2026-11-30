# 03. Autenticación y onboarding

## Punto de partida

BP ya tiene un producto de identidad compatible con OAuth 2.0 y OpenID Connect. **La plataforma no implementa lógica de autenticación**: el producto valida credenciales, lleva intentos y bloqueos, maneja OTP y passkeys y emite los tokens. En los diagramas aparece como "Servidor de Identidad". La propuesta define qué flujo usa cada aplicación y cómo se conecta el onboarding facial.

## Flujo recomendado según el estándar

La recomendación es **Authorization Code con PKCE** (RFC 7636) para la web y para la app. Es el flujo que exigen OAuth 2.1 y las buenas prácticas de seguridad de OAuth (RFC 9700) para cualquier aplicación con usuario:

- El usuario se autentica ante el Servidor de Identidad, nunca ante la aplicación.
- La aplicación recibe un **código de autorización** de un solo uso y lo canjea por tokens.
- **PKCE** asegura que solo quien inició el login pueda canjear ese código, aunque alguien lo intercepte.
- El Servidor de Identidad puede pedir un segundo factor, aplicar bloqueos y evaluar el riesgo antes de entregar el código.

## Cómo se aplica en BP: pantallas propias

En la banca del Ecuador el cliente inicia sesión en **las pantallas del propio banco**, no en una página del proveedor de identidad, y esta propuesta mantiene esa práctica. El flujo sigue siendo Authorization Code con PKCE; solo cambia quién dibuja la pantalla:

1. La pantalla de la web o de la app cifra la credencial con la llave pública del Servidor de Identidad, así que ni el gateway ni los BFF pueden leerla.
2. La envía a la API de login embebido del producto (en proceso de estandarización en IETF como *OAuth 2.0 for First-Party Applications*). El Servidor de Identidad la valida y, si hace falta, pide OTP o passkey.
3. El login termina en el **mismo código de autorización**, que se canjea con **PKCE**. Los tokens son estándar y la clave nunca llega al endpoint de tokens.

**Por qué no redirigir a la página del IdP en los canales propios:** el cliente no sale de la app ni del dominio del banco, la experiencia es la que ya conoce y, contra malware o phishing, una página del IdP no protege más que una pantalla propia. La defensa real son las passkeys, la confirmación reforzada y la atestación de la app. La redirección se reserva para terceros, que nunca deben ver las pantallas ni las claves de BP.

| Aplicación | Cómo obtiene y guarda los tokens | Por qué |
|---|---|---|
| Banca Web (Angular) | El BFF Web hace el flujo y guarda los tokens; el navegador solo recibe una cookie `HttpOnly` | Un ataque XSS no puede robar tokens que no están en el navegador |
| App Móvil (Flutter) | La app hace el flujo con PKCE y los tokens quedan ligados a una llave del teléfono (DPoP) | Un token robado no sirve en otro dispositivo |
| Backoffice | Authorization Code + PKCE con Microsoft Entra ID | Usa el SSO y la MFA corporativos |
| Servicio a servicio | Client Credentials con mTLS | No hay usuario; cada servicio se identifica con su certificado |
| Terceros de Open Finance (a futuro) | Redirección a la pantalla del IdP con el perfil FAPI 2.0 | Un tercero nunca debe ver las pantallas ni las claves de BP |

**Flujos descartados:** Implicit (el token viaja en la URL) y Resource Owner Password (la clave llega al endpoint de tokens); RFC 9700 desaconseja ambos. Tampoco se guardan tokens en el navegador.

Antes de configurarlo hay que confirmar que el producto de BP ofrezca login embebido que termine en un código de autorización, passkeys y confirmación reforzada. Si no, Keycloak es la alternativa, porque permite ese login desde pantallas propias.

## Onboarding con reconocimiento facial

![Onboarding con reconocimiento facial](../diagramas/secuencias/01-onboarding-facial.png)

El reconocimiento facial es parte del flujo de autenticación porque **da el nivel de confianza inicial a la credencial**:

- La persona toma foto de su cédula y una selfie con **prueba de vida** (detecta fotos, máscaras y deepfakes).
- La selfie se compara con la foto oficial del **Registro Civil** y se revisan las listas de lavado de activos (UAFE, OFAC, ONU, PEP).
- Si todo está bien, se crea el cliente en el core y el usuario en el Servidor de Identidad, y la app registra una **passkey** que el cliente desbloquea con su huella o Face ID.
- Si hay dudas, un analista revisa el caso en el backoffice.
- La biometría es un dato sensible para la LOPDP: se pide consentimiento explícito antes de la captura, la plataforma no guarda la plantilla biométrica y la evidencia queda cifrada en S3 con la llave del cliente. El contrato con el proveedor le prohíbe conservar las imágenes después de la verificación.

Para la biometría se contrata un proveedor certificado (ISO 30107-3), por ejemplo **Facephi**, con presencia en la banca de la región, **FaceTec** o **iProov**. Se conecta mediante un adaptador, así que cambiar de proveedor no afecta al resto.

## Ingreso diario y transferencias

![Login móvil y confirmación de transferencia](../diagramas/secuencias/02-login-movil-stepup.png)

| Método | Uso |
|---|---|
| Passkey con huella o Face ID | Principal. Resiste phishing y la biometría la valida el teléfono, nunca sale del dispositivo. |
| Usuario + clave + OTP | Respaldo, por ejemplo en un equipo nuevo. |
| Nueva prueba de vida facial | Recuperación de la cuenta o cambio de teléfono. |

Para transferir, el BFF pide una **confirmación reforzada (step-up)**: la app muestra el monto y el beneficiario, el cliente confirma con su passkey y el Servidor de Identidad entrega un token válido solo para esa operación (el detalle viaja como *Rich Authorization Request*, RFC 9396). Así, aunque roben la sesión, no se puede cambiar el monto ni el beneficiario.

## Controles adicionales

- **Atestación de la app** (Play Integrity en Android, App Attest en iOS): solo la app original puede hacer login y operaciones. En el login lo verifica el Autorizador de Atestación del API Gateway.
- **WAF con protección contra bots** y límites de intentos por IP, dispositivo y cuenta.
- **Mensajes genéricos** ("usuario o clave incorrectos"), bloqueo progresivo y tokens de 5 minutos.
- **Protección de la app en tiempo de ejecución (RASP)** contra root, jailbreak, depuración y manipulación, con productos de la industria como **Talsec**, **Promon SHIELD** o **Appdome**, que se integran en Flutter sin cambiar el código de negocio.
