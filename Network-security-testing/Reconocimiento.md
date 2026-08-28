# Reconocimiento y Escaneo de Redes

Esta fase agrupa todo el proceso inicial de un engagement de red: identificar qué hosts están vivos, qué puertos y servicios exponen, y qué corre detrás de esos servicios. Es la base sobre la que se construyen las fases posteriores de análisis de vulnerabilidades y explotación, por lo que su exhaustividad determina la calidad del resto de la evaluación.

## Descubrimiento de hosts (Host Discovery)
Antes de escanear puertos, es necesario determinar qué direcciones IP dentro del rango objetivo están activas, para evitar perder tiempo escaneando hosts inexistentes. En redes internas suele bastar con ARP o ICMP; en redes externas, el descubrimiento por ICMP frecuentemente está bloqueado por firewalls, por lo que se recurre a otras técnicas.
* Técnicas comunes:
  - **Red interna (ARP scan):** más confiable en la misma red local, ya que ARP normalmente no está filtrado.
    `nmap -sn -PR 192.168.1.0/24`
  - **Red interna/externa (ICMP echo):**
    `nmap -sn -PE 10.0.0.0/24`
  - **Cuando ICMP está bloqueado (TCP/UDP ping):**
    `nmap -sn -PS22,80,443 -PU53 objetivo.com`
* Referencias
  https://nmap.org/book/host-discovery.html
  https://owasp.org/www-project-web-security-testing-guide/

## Escaneo completo recomendado (todos los puertos + detección de versión y OS):
  `nmap -sS -sV -sC -O -p- -T4 -oA reconocimiento_objetivo objetivo.com`

  Desglose de banderas:
  - `-sS` → SYN scan (requiere privilegios; usar `sudo` si es necesario)
  - `-sV` → detección de versión de servicios
  - `-sC` → ejecuta scripts NSE por defecto (banner grabbing, checks básicos)
  - `-O` → detección de sistema operativo
  - `-p-` → escanea los 65535 puertos (no solo el top 1000)
  - `-T4` → timing agresivo, buen balance velocidad/fiabilidad en redes estables
  - `-oA reconocimiento_objetivo` → guarda la salida en los 3 formatos (.nmap, .xml, .gnmap) con ese prefijo, útil para trazabilidad del reporte

* Variante más agresiva (incluye traceroute y scripts por defecto/seguridad):
  `nmap -A -p- -T4 -v -oA reconocimiento_objetivo objetivo.com`
  `-A` habilita de una vez `-O`, `-sV`, `-sC` y traceroute; `-v` da salida detallada en tiempo real, útil en escaneos largos.

* Nota de metodología:
Un escaneo con `-p-` y `-A` puede tardar considerablemente más en redes grandes o con filtrado agresivo. Para reconocimiento rápido inicial, conviene correr primero un escaneo liviano (`-sS -T4` sobre el top 1000) y, en paralelo o después, el escaneo completo en segundo plano para no bloquear el resto del engagement.
## Escaneo de puertos TCP
El escaneo de puertos TCP identifica qué servicios están escuchando en un host, mediante distintas técnicas que varían en velocidad, sigilo y fiabilidad según el contexto (con o sin privilegios, presencia de firewall/IDS).
* Tipos de escaneo:
  - **SYN Scan (semi-abierto):** el más usado por defecto; no completa el three-way handshake, lo que lo hace más rápido y algo más sigiloso. Requiere privilegios elevados.
    `nmap -sS -p- objetivo.com`
  - **Connect Scan:** completa el handshake TCP completo; se usa cuando no hay privilegios para hacer SYN scan, pero es más detectable y queda registrado en logs de la aplicación.
    `nmap -sT -p 1-1000 objetivo.com`
  - **ACK Scan:** no determina puertos abiertos/cerrados, sino si existe filtrado (firewall) delante del host; útil para mapear reglas de firewall.
    `nmap -sA -p 80,443 objetivo.com`
* Recomendación de uso:
Iniciar con un escaneo rápido de los 1000 puertos más comunes, y luego correr un escaneo completo (`-p-`) en segundo plano para no extender demasiado los tiempos de reconocimiento inicial.
* Referencias
  https://nmap.org/book/scan-methods.html

## Escaneo de puertos UDP
UDP es un protocolo sin conexión, lo que hace su escaneo considerablemente más lento y menos confiable que TCP: un puerto sin respuesta puede estar abierto (el servicio no respondió) o filtrado, y solo se reporta como "cerrado" si se recibe un mensaje ICMP port-unreachable. Muchos servicios críticos en redes internas corren sobre UDP (DNS, SNMP, NTP, DHCP), por lo que omitir este escaneo deja puntos ciegos importantes.
* Recomendación:
Limitar el escaneo UDP a los puertos más relevantes en lugar de escanear el rango completo, para mantener tiempos razonables.
`nmap -sU --top-ports 100 objetivo.com`
Para mayor velocidad en redes internas grandes, complementar con herramientas especializadas como `unicornscan` o ajustar el timing de Nmap (`-T4`).
* Referencias
  https://nmap.org/book/scan-methods-udp-scan.html

## Enumeración de servicios
Una vez identificados los puertos abiertos, el siguiente paso es determinar exactamente qué servicio y versión corre detrás de cada uno, y extraer toda la información posible que exponga (banners, configuraciones, usuarios, recursos compartidos). Esta información es la que luego se correlaciona con vulnerabilidades conocidas (CVEs).
* Detección de versión y scripts básicos:
  `nmap -sV -sC -p <puertos> objetivo.com`
* Enumeración por servicio (ejemplos comunes en redes internas):
  - **SMB:** `enum4linux -a objetivo.com` / `smbclient -L //objetivo.com/ -N`
  - **DNS (zone transfer):** `dig axfr @ns1.objetivo.com objetivo.com`
  - **SNMP:** `snmpwalk -v2c -c public objetivo.com`
  - **LDAP:** `ldapsearch -x -h objetivo.com -b "dc=dominio,dc=com"`
  - **RPC:** `rpcclient -U "" -N objetivo.com`
* Recomendación:
Documentar siempre la versión exacta detectada de cada servicio, ya que es el dato clave para la siguiente fase de análisis de vulnerabilidades; evitar asumir versiones sin confirmarlas con al menos dos técnicas (banner grabbing + script de detección).
* Referencias
  https://nmap.org/book/man-version-detection.html
  https://owasp.org/www-project-web-security-testing-guide/