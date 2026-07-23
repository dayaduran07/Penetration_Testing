# Configuración de seguridad de cookies

Las cookies son uno de los mecanismos más utilizados por las aplicaciones web para mantener el estado a través de un protocolo sin estado como HTTP, siendo empleadas principalmente para gestión de sesiones, autenticación y almacenamiento temporal de datos. Debido a la información sensible que suelen contener (tokens de sesión, identificadores de autenticación), representan un vector de ataque prioritario para actores maliciosos. Por diseño, las cookies no garantizan por sí mismas la confidencialidad ni la integridad de la información que almacenan, por lo que es responsabilidad de la aplicación establecer correctamente los atributos y prefijos de seguridad disponibles para reducir su superficie de ataque frente a amenazas como robo de sesión, XSS, CSRF y ataques de intermediario (MitM).

Las cookies, especialmente las de sesión, son un vector crítico de ataque cuando no se configuran con los atributos de seguridad adecuados. Una cookie mal configurada puede ser robada mediante XSS, interceptada en tránsito, o reutilizada en ataques de falsificación de solicitudes entre sitios (CSRF).

## Secure
El atributo `Secure` indica al navegador que la cookie solo debe enviarse a través de una conexión cifrada (HTTPS). Sin este atributo, si la aplicación es accesible también por HTTP, o si un atacante logra forzar una petición no cifrada, la cookie puede ser interceptada en texto claro mediante un ataque de intermediario (MitM).
* Recomendación:
Establecer el atributo `Secure` en todas las cookies, especialmente en las de sesión y autenticación, incluso si la aplicación redirige todo el tráfico a HTTPS.
`Set-Cookie: session_id=abc123; Secure`
* Referencias
  https://cwe.mitre.org/data/definitions/614.html
  https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html

## HttpOnly
El atributo `HttpOnly` evita que la cookie sea accedida mediante scripts del lado del cliente (JavaScript), como `document.cookie`. Sin este atributo, si la aplicación es vulnerable a Cross-Site Scripting (XSS), un atacante puede robar directamente el token de sesión y suplantar al usuario.
* Recomendación:
Establecer el atributo `HttpOnly` en todas las cookies que no necesiten ser leídas por JavaScript, particularmente las de sesión.
`Set-Cookie: session_id=abc123; HttpOnly`
* Referencias
  https://cwe.mitre.org/data/definitions/1004.html
  https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html

## SameSite
El atributo `SameSite` controla si la cookie se envía en solicitudes originadas desde otro sitio (cross-site), mitigando ataques de tipo CSRF. Puede tomar tres valores: `Strict` (nunca se envía en contexto cross-site), `Lax` (se envía solo en navegaciones de nivel superior con métodos seguros como GET) o `None` (se envía siempre, requiere `Secure`). Omitir este atributo o usar `None` sin `Secure` amplía la superficie de ataque frente a CSRF.
* Recomendación:
Configurar `SameSite=Strict` para cookies de sesión en aplicaciones internas o administrativas, y `SameSite=Lax` cuando la aplicación reciba usuarios desde enlaces externos legítimos. Si se requiere `SameSite=None`, debe combinarse obligatoriamente con `Secure`.
`Set-Cookie: session_id=abc123; SameSite=Strict`
* Referencias
  https://cwe.mitre.org/data/definitions/352.html
  https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html

## Cookie sin fecha de expiración / Max-Age (persistencia excesiva)
Una cookie de sesión sin `Expires` ni `Max-Age` se comporta como cookie de sesión del navegador, pero si se le asigna una expiración excesivamente larga, el token de sesión permanece válido y almacenado en el dispositivo del usuario por un periodo prolongado, aumentando la ventana de oportunidad para que un atacante la reutilice si logra obtenerla.
* Recomendación:
Definir un tiempo de vida corto y acorde al riesgo de la aplicación para cookies de sesión (`Max-Age` o `Expires`), e invalidar la sesión en el servidor tras el cierre de sesión o inactividad prolongada, independientemente del valor configurado en el navegador.
`Set-Cookie: session_id=abc123; Max-Age=1800; Secure; HttpOnly`
* Referencias
  https://cwe.mitre.org/data/definitions/613.html
  https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html

## Alcance de Domain y Path
Los atributos `Domain` y `Path` definen en qué subdominios y rutas es válida la cookie. Configurar `Domain` de forma demasiado amplia (por ejemplo, `.ejemplo.com` en lugar de `app.ejemplo.com`) expone la cookie a todos los subdominios, incluidos aquellos con menor nivel de seguridad o control (subdominios de terceros, entornos de desarrollo, etc.), ampliando la superficie de ataque.
* Recomendación:
Restringir `Domain` al subdominio específico que necesita la cookie y `Path` al directorio mínimo necesario, evitando declarar el dominio raíz salvo que sea estrictamente necesario.
`Set-Cookie: session_id=abc123; Domain=app.ejemplo.com; Path=/`
* Referencias
  https://cwe.mitre.org/data/definitions/565.html
  https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie

## Prefijos de cookies (__Secure- y __Host-)
Los prefijos de nombre de cookie son un mecanismo que permite al navegador validar, de forma nativa, que ciertos atributos de seguridad fueron correctamente establecidos por el servidor, ya que las cookies por diseño no garantizan la integridad de sus propios atributos. El prefijo `__Secure-` exige que la cookie tenga el atributo `Secure`. El prefijo `__Host-` es más estricto: exige `Secure`, prohíbe el atributo `Domain` y requiere `Path=/`, vinculando la cookie exclusivamente al host que la estableció.
* Recomendación:
Utilizar el prefijo `__Host-` en cookies de sesión siempre que sea posible, ya que ofrece la configuración más restrictiva y evita ataques de "cookie tossing" desde subdominios no confiables.
`Set-Cookie: __Host-session_id=abc123; Path=/; Secure; HttpOnly; SameSite=Strict`
* Referencias
  https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/06-Session_Management_Testing/02-Testing_for_Cookies_Attributes
  https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie#cookie_prefixes
