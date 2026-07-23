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
El encabezado `Access-Control-Allow-Origin` forma parte del mecanismo CORS (Cross-Origin Resource Sharing) y le indica al navegador qué orígenes distintos al propio tienen permiso para leer la respuesta de un recurso. Una configuración incorrecta, como el uso de un valor comodín (`*`) combinado con credenciales, o la reflexión dinámica del origen de la petición sin validación, puede permitir que sitios maliciosos lean datos sensibles de la aplicación en nombre de la víctima.
* Recomendación:
Definir una lista blanca explícita de orígenes confiables en lugar de usar `*`, especialmente cuando la respuesta incluye datos sensibles o se envían credenciales (`Access-Control-Allow-Credentials: true`). Validar el origen contra la lista blanca en el servidor antes de reflejarlo en la respuesta.
`Access-Control-Allow-Origin: https://dominio-confiable.com`
* Referencias
  https://cwe.mitre.org/data/definitions/942.html
  https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Origin

## Cross-Origin-Opener-Policy
El encabezado `Cross-Origin-Opener-Policy` (COOP) controla si un documento comparte un mismo contexto de navegación de nivel superior (browsing context group) con ventanas abiertas desde otros orígenes. Sin esta protección, un sitio malicioso puede abrir la aplicación en una nueva pestaña y mantener una referencia a su objeto `window`, lo que habilita ataques como Cross-Origin window referencing y ciertos vectores de Spectre.
* Recomendación:
Establecer una política que aísle el contexto de navegación de orígenes no confiables.
`Cross-Origin-Opener-Policy: same-origin`
* Referencias
  https://cwe.mitre.org/data/definitions/1021.html
  https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cross-Origin-Opener-Policy

## Cross-Origin-Embedder-Policy
El encabezado `Cross-Origin-Embedder-Policy` (COEP) evita que el documento cargue recursos de otros orígenes que no otorguen explícitamente permiso mediante CORS o CORP. Sin este control, la aplicación puede quedar expuesta a ataques de tipo side-channel (como Spectre), ya que recursos cross-origin pueden cargarse sin restricción y quedar accesibles en el mismo proceso de renderizado.
* Recomendación:
Forzar que todos los recursos embebidos cuenten con autorización explícita de origen cruzado.
`Cross-Origin-Embedder-Policy: require-corp`
* Referencias
  https://cwe.mitre.org/data/definitions/1021.html
  https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cross-Origin-Embedder-Policy

## Cross-Origin-Resource-Policy
El encabezado `Cross-Origin-Resource-Policy` (CORP) le permite a un servidor indicar qué orígenes pueden incluir un recurso determinado (imágenes, scripts, etc.) mediante etiquetas como `<img>` o `<script>`. Sin esta cabecera, recursos sensibles pueden ser embebidos por sitios de terceros, facilitando ataques como filtración de información a través de canales laterales o abuso de recursos.
* Recomendación:
Restringir la carga del recurso únicamente al mismo origen o al mismo sitio, según corresponda.
`Cross-Origin-Resource-Policy: same-origin`
* Referencias
  https://cwe.mitre.org/data/definitions/346.html
  https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cross-Origin-Resource-Policy

# HTTP header information disclosure

Los encabezados de respuesta HTTP pueden revelar información técnica sobre la infraestructura, el software y las versiones utilizadas por una aplicación. Esta información, aunque no representa una vulnerabilidad explotable por sí sola, facilita el reconocimiento por parte de un atacante, permitiéndole identificar componentes con vulnerabilidades conocidas (CVEs) y reducir el esfuerzo necesario para planear un ataque dirigido.

## Server
El encabezado `Server` indica el software (y a menudo la versión) del servidor web que procesa la solicitud, por ejemplo `Apache/2.4.41` o `nginx/1.18.0`. Divulgar la versión específica permite a un atacante buscar vulnerabilidades conocidas asociadas a esa versión exacta.
* Recomendación:
Configurar el servidor para omitir el encabezado o mostrar únicamente el nombre genérico del software, sin número de versión ni sistema operativo.
`Server: nginx`
* Referencias
  https://cwe.mitre.org/data/definitions/200.html
  https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/02-Fingerprint_Web_Server

## X-Powered-By
El encabezado `X-Powered-By` revela la tecnología de backend utilizada, como `PHP/7.4.3` o `ASP.NET`, incluyendo en muchos casos la versión exacta. Esta información facilita a un atacante identificar el stack tecnológico y buscar exploits públicos asociados a versiones específicas.
* Recomendación:
Eliminar este encabezado de las respuestas del servidor, ya que no aporta ningún valor funcional y solo expone información innecesaria.
* Referencias
  https://cwe.mitre.org/data/definitions/200.html
  https://owasp.org/www-project-secure-headers/#x-powered-by

## X-AspNet-Version
Este encabezado, específico de aplicaciones desarrolladas en ASP.NET, revela la versión exacta del framework utilizado. Al igual que otros encabezados de divulgación de información, permite a un atacante correlacionar la versión con vulnerabilidades públicas conocidas para ese framework.
* Recomendación:
Deshabilitar el envío de este encabezado a nivel de configuración de la aplicación (`web.config`), estableciendo `enableVersionHeader` en `false`.
* Referencias
  https://cwe.mitre.org/data/definitions/200.html
  https://owasp.org/www-project-secure-headers/

## Public-Key-Pins (HPKP)
`Public-Key-Pins` (HTTP Public Key Pinning) fue un mecanismo que permitía a un sitio especificar qué claves públicas de certificados TLS eran válidas, para prevenir ataques de intermediario mediante certificados fraudulentos. Este encabezado fue deprecado por los principales navegadores debido al alto riesgo de "auto-secuestro" (self-inflicted denial of service): una configuración incorrecta o la pérdida de la clave privada podía dejar un dominio completo inaccesible de forma permanente.
* Recomendación:
No implementar este encabezado, ya que está obsoleto y sin soporte en navegadores modernos. Como alternativa para reforzar la confianza en el certificado, se recomienda utilizar Certificate Transparency y CAA (Certification Authority Authorization) records en el DNS.
* Referencias
  https://cwe.mitre.org/data/definitions/295.html
  https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Public-Key-Pins

