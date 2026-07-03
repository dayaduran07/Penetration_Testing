# HTTP HEADERS CONFIGURATION
Este archivo contiene una recopilación de los principales HTTP Security Headers utilizados en aplicaciones web, junto con su propósito, posibles configuraciones inseguras y su impacto en la seguridad.
El objetivo de este documento es servir como guía de estudio y referencia práctica durante análisis de seguridad web (Web Application Penetration Testing).
Aquí se incluyen headers comunes, ejemplos de implementación segura e insegura, y notas sobre cómo pueden ser evaluados durante pruebas con herramientas como Burp Suite o inspección manual de tráfico HTTP.
Este material está basado en prácticas de seguridad web y buenas recomendaciones de OWASP.
https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html
# TOOLS
* Burp Suite
* Postman Collection
* Curl Linux
  
## Strict Transport Security
El encabezado de respuesta HTTP Strict-Transport-Security(a menudo abreviado como HSTS) indica a los navegadores que solo accedan al sitio web mediante HTTPS, incluso si un usuario intenta conectarse a través de HTTP.

* Recomendación:

`Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`

`Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`

Si el encabezado no se encuentra implementado, se debe configurar

* Referencias:
  
https://owasp.org/Top10/A05_2021-Security_Misconfiguration/

https://cwe.mitre.org/data/definitions/523.html

https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security

https://github.com/moxie0/sslstrip

## Content Security Policy
Content Security Policy (CSP) es una función de seguridad que se utiliza para especificar el origen del contenido que se permite cargar en un sitio web o en una aplicación web. Es una capa adicional de seguridad que ayuda a detectar y mitigar ciertos tipos de ataques, incluidos los ataques de (XSS) y los ataques de inyección de datos. Estos ataques se utilizan para todo, desde el robo de datos y la alteración de sitios web hasta la distribución de malware.

* NOTA : Este encabezado es relevante para aplicarse en páginas que pueden cargar e interpretar scripts y código, pero podría carecer de sentido en la respuesta de una API REST que devuelve contenido que no se va a renderizar
* Recomendación
  Al configurar las directivas CSP, también puedes utilizar algunas palabras clave de CSP:
```
None: Impide la carga de recursos desde cualquier origen.
Self: Apunta a la URL del documento (dominio + puerto).
Unsafe-inline: Permite la ejecución de scripts en línea. (Esto no se considera una buena práctica)
Unsafe-eval: Permite la ejecución de funciones de evaluación como eval(). (Esto no se recomienda)
No se debe permitir wildcards (*) ya que permiten que se cargue cualquier contenido sin limitaciones
```

* Referencias
  https://owasp.org/Top10/A05_2021-Security_Misconfiguration/

  https://developer.mozilla.org/es/docs/Web/HTTP/CSP

  https://owasp.org/www-project-secure-headers/

  https://content-security-policy.com/
  
## X-Frame-Options
El encabezado de respuesta HTTP X-Frame-Options se puede utilizar para indicar si se debe permitir o no que un navegador muestre una página en un <frame>, <iframe>, <embed> o <object>. Los sitios pueden utilizar esto para evitar ataques de «clickjacking», asegurándose de que su contenido no se incruste en otros sitios.

Se puede omitir X-Frame-Options siempre y cuando se utilice el encabezado CSP con el argumento «frame-ancestors».

* Recommendación
Si es posible, utiliza la directiva «frame-ancestors» de la Política de Seguridad de Contenido (CSP).

`X-Frame-Options: DENY`

`X-Frame-Options: sameorigin`

* Referencias
  https://owasp.org/Top10/A05_2021-Security_Misconfiguration/

  https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html
  
## X-XSS-Protection
El encabezado de respuesta HTTP «X-XSS-Protection» es una función de Internet Explorer, Chrome y Safari que impide que se cargue una página cuando detecta ataques de scripts entre sitios (XSS). 

Esta protección ya no es necesaria en los navegadores modernos cuando el sitio implementa una configuración sólida de Content-Security-Policy (CSP) que deshabilita el uso de JavaScript en línea («unsafe-inline»). Sin embargo, brinda protección a los usuarios de navegadores más antiguos que no son compatibles con CSP.

* Recomendación
  Ya no se recomienda el encabezado X-XSS-Protection, pero si se va a utilizar, debe configurarse de la siguiente manera:
`X-XSS-Protection: 0`

* Referencias
  https://owasp.org/Top10/A05_2021-Security_Misconfiguration/

  https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-XSS-Protection
  
## X-Content-Type-Options
Algunos navegadores intentan determinar el tipo de contenido y la codificación de la respuesta incluso cuando estas propiedades están definidas correctamente. Esto puede hacer que la aplicación web sea vulnerable a ataques de secuencias de comandos entre sitios (XSS)

* Recomendación: Configure correctamente el encabezado Content-Type en todo el sitio.
  `X-Content-Type-Options: nosniff`

  Si el encabezado no se encuentra implementado, se debe configurar
  
* Referencias:
https://owasp.org/Top10/A05_2021-Security_Misconfiguration/

https://developer.mozilla.org/es/docs/Web/HTTP/Headers/X-Content-Type-Options
## Content-Type
El encabezado de representación Content-Type se utiliza para indicar el tipo de medio original del recurso (antes de que se aplique cualquier codificación de contenido para su envío). Si no se configura correctamente, el recurso (por ejemplo, una imagen) podría interpretarse como HTML, lo que daría lugar a vulnerabilidades de tipo XSS.

* Recomendación
`Content-Type: text/html; charset=UTF-8`

NOTA: el atributo charset es necesario para prevenir ataques XSS en páginas HTML
* Referencia
  https://owasp.org/www-project-web-security-testing-guide/latest/6-Appendix/D-Encoded_Injection
## Cache-Control
El encabezado Cache-Control define cómo los navegadores y las cachés intermedias almacenan las respuestas en caché
* Recomendaciones
  
`Utiliza «no-store» para datos confidenciales a fin de evitar cualquier forma de almacenamiento en caché`

`Utiliza «private» para permitir el almacenamiento en caché únicamente en cachés no compartidas (específicas del usuario) y para evitar el almacenamiento en cachés compartidas (ten en cuenta que las cachés privadas aún pueden conservar la respuesta)`

`Evita confiar en el comportamiento predeterminado del almacenamiento en caché para contenido sensible o protegido.
Ten en cuenta que «no-cache» no impide el almacenamiento en caché; permite que las cachés almacenen respuestas. Requiere una revalidación con el servidor de origen antes de su reutilización`

* Referencias
  https://developer.mozilla.org/es/docs/Web/HTTP/Headers/Cache-Control

  https://cwe.mitre.org/data/definitions/200.html

## Permissions-Policy
Permissions-Policy te permite controlar qué orígenes pueden utilizar qué funciones del navegador, tanto en la página de nivel superior como en los marcos incrustados. Para cada función controlada por Feature Policy, la función solo se habilita en el documento o marco actual si su origen coincide con la lista de orígenes permitidos. Esto significa que puedes configurar tu sitio para que nunca permita que se activen la cámara o el micrófono. Esto evita que una inyección, por ejemplo, un XSS, active la cámara, el micrófono u otra función del navegador.
* Recomendación
Configúralo y desactiva todas las funciones que tu sitio no necesite, o permítelas únicamente para los dominios autorizados:

`Permissions-Policy: geolocation=(), camera=(), microphone=()`

NOTA: En este ejemplo se desactivan la geolocalización, la cámara y el micrófono para todos los dominios.
* Referencias
https://owasp.org/Top10/A05_2021-Security_Misconfiguration/
https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Feature-Policy

## Referrer-Policy
El encabezado `Referer` es un encabezado de solicitud que indica el sitio del que proviene el tráfico. Si no se implementan medidas de prevención adecuadas, la URL en sí, e incluso la información confidencial que contiene, se filtrará a otros sitios. 
* Recomendación:
Los navegadores admiten la política de referenciador desde 2014. Hoy en día, el comportamiento predeterminado en los navegadores modernos es dejar de enviar toda la información del referenciador (origen, ruta y cadena de consulta) al mismo sitio, y enviar únicamente el origen a otros sitios. Sin embargo, dado que es posible que no todos los usuarios utilicen los navegadores más recientes, sugerimos forzar este comportamiento enviando este encabezado en todas las respuestas.

`Referrer-Policy: strict-origin-when-cross-origin`

* Referencias
  https://cwe.mitre.org/data/definitions/200.html

  https://www.acunetix.com/vulnerabilities/web/insecure-referrer-policy/
# HTTP Cross-Origin

## Access-Control-Allow-Origin
## Cross-Origin-Opener-Policy
## Cross-Origin-Embedder-Policy
## Cross-Origin-Resource-Policy

# HTTP header information disclosure
## Server
## X-Powered-By
## X-AspNet-Version
## Public-Key-Pins (HPKP)
