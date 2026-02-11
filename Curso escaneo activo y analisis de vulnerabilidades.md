---
date: 23-09-10
tags:
  - Ciberseguridad
  - platzi
  - curso
---
## Ip logger
 son herramientas que permiten capturar la ip de una persona que abre un link que se le manda, se puede recolectar la siguiente informacion:
 - IP
- Pais
- Fecha y hora
- [[Referencias#User agent | User Agent]]
- [[Referencias#ISP | ISP]]
- Host Name

Herramientas que permiten hacer ip logs:
-[Grabbify](https://grabify.link/)
-[Ip Logger](https://iplogger.org/es/)


## Banner Grabbling

consiste en hacer una peticion de coneccion a un servicio que esta corriendo en un puerto para conseguir capturar el banner, que es la respuesta a la peticion de coneccion en la que se especifica que software esta corriendo y que version

sirve para detectar vulnerabilidades en servicios desactualzados

Herramientas que permiten hacer banner grabbling

-[[Software Tools#Nmap | Nmap]]
	Nmap tiene un script que sirve para hacer banner grabbling
		<pre>nmap -p (puerto) --script=banner (ip destino)</pre>

-[[Software Tools#Netcat | Netcat]]
	Para usar netcat y obtener información del puerto simplemente tendríamos que ejecutarlo con **nc IP PUERTO** 
	 <pre>netcat (ip destino)(puerto) </pre>

-[[Software Tools#Telnet | Telnet]]
	Para hacerlo con telnet sería exactamente igual que con Netcat. Ejecutamos el comando pasándole simplemente IP y PUERTO
	<pre>telnet (ip destino)(puerto)</pre>


## Enumeracion De Sub Dominios

![[composicion link.png]]

La enumeración de sub dominios es parte de la fase de reconocimiento en el hacking ético, sirve para ampliar la superficie de ataque 

Esto se puede hacer de varias formas 

### consultas en motores de búsqueda 
Esto se puede lograr con [[Referencias#google Dorking | Google Dorking ]]
<Pre> site : example.com -www </pre>

### Fuerza bruta
Algunas herramientas utilizan el método de listas o combinación de palabras para lograr encontrar sub dominios.
-subBrute
-[[Software Tools#Sublist3r | Sublist3r]]

## Fingerprinting de aplicaciones web

El fingerprinting o la huella digital **es toda aquella información sistemática que dejamos sobre un dispositivo informático cada vez que lo utilizamos**

![[Tecnicas_de_fingerprinting_-_LISA_Institute.webp]]


## Identificancion de waf(web aplication firewall)

Un [WAF](https://www.cloudflare.com/learning/ddos/glossary/web-application-firewall-waf/) (Web Application Firewall, identifica las conexiones y peticiones) **es un sistema de defensa para sitios web, que sirve para bloquear peticiones de tipo malicioso al website,** si bien es posible encontrar algunas técnicas para burlar los waf dependiendo de la tecnología y versión de este.

También es posible encontrar:

**IDS:** Intrusion Detection System.

**IPS:** Intrusion Prevention System.

Herramientas que sirven para identificar el waf:

-[[Software Tools#Nmap| Nmap]]
	Nmap posee un script que sirve para identificar que waf esta corriendo en una app web
	<pre>nmap –script=http-waf-fingerprint targetweb.com </pre>

-[[Software Tools#Telnet| Telnet]]
	Telnet utilizado principalmente por administradores de red y probadores de penetración. Telnet le permite conectarse a hosts remotos a través de cualquier puerto, como se indicó anteriormente.

- Los parámetros HTTP a menudo se dejan (o insertan) en los encabezados de respuesta de los firewalls de aplicaciones web.
- Telnet se puede utilizar para obtener información básica de recopilación, como el servidor y [galletas](https://geekflare.com/es/secure-cookie-flag-in-tomcat/) utilizado en la toma de huellas dactilares.
	 <pre> Telnet Targetwebsite.com 80</pre>
luego de hacer la coneccion correr el siguiente comando:
<pre> HEAD / HTTP / 1.1</pre>

-[[Software Tools#Wafw00f|Wafw00f]]
Sintaxis:
<pre>$ wafw00f  url></pre>

## Ping y Traceroute
Las herramientas Ping y traceroute funcionan bajo el protocolo icmp el cual trabaja en la capa 3 del  [[Software Tools#Modelo OSI|Modelo OSI]]
	- la herramienta ping sirve para comprobar si hay coneccion entre dos maquinas 
		- devuelve informacion como el SO(Sistema Operativo) 


la sintaxis para lanzar un ping es :

<per>ping -opcion dominio/ip</per>

que devuelve algo como 

![[ping.jpg]]

-**icmp**:
- **Protocolo de mensajes de control de Internet [(ICMP)](https://www.fortinet.com/lat/resources/cyberglossary/internet-control-message-protocol-icmp). Verifica si los datos llegan a su destino y en el momento correcto**
    
- Se usa para diagnosticar problemas en la red

-**Ttl**:
	Determina cuánto tiempo se debe almacenar en caché una consulta o contenido, en las redes es el **tiempo de vida time to live [(TTL).](https://www.fortinet.com/lat/resources/cyberglossary/what-is-ttl)**

-**Traceroute**:
	Permite ver por dónde pasa un paquete antes de llegar a su destino final (no es una conexión directa, pasa por distintos dispositivos).

	 Sintaxis:
<pre> traceroute dominio</pre>
	 
## Nslookup
	Nslookup (Name Server Look Up), es una técnica de footprinting que sirve para identificar un IP en base a un dns, la herramienta se utiliza de forma web o mediante línea de comandos (CLI).
Sintaxis
<Pre>Nslookup [option] [www.example.com]</pre>

## Netdiscover
Netdiscover utiliza principalmente peticiones de tipo arp que funcionan en la capa dos y tres del [[Software Tools#Modelo OSI|Modelo Osi]]
Net discover envía le pregunta ¿Quien tiene esa ip?
Esta herramienta está desarrollado principalmente para redes Wireless sin resolución dhcp
Sintaxis:
<Pre>Netdiscover -i [interfase] -r [IP /range]</pre>

## SSLscan
	SSLscan es una herramienta que consulta certificados ssl de un servicio
Para determinar el cifrado que usa, esta herramienta también muestra el waf y algunos subdominios.
Sintaxis:

<Pre>sslscan [options] [host:port | host]</pre>

## Enum4linux
	Es una herramienta para enumerar informacion de Windows y samba 
Es decir información de lo que se comparte por red, tanto las carpetas como impresoras y los usuarios que pueden acceder(para que eso sea posible el estado del registro de Windows debe ser : HKEY_LOCAL_MACHINE/CURRENTCONTROLSET/ RestricAnonnimous =0 )

Sintaxis:
<Pre>Enum4linux [option] IP </pre>


## Gobuster

Gobuster en Kali Linux
<h6>Para saber si está instalado Gobuster</h6>

<p><code>gobuster version</code> o <code>gobuster</code></p>
<p><strong>Actualizar si no esta en su versión más reciente</strong> </p>

<h6>Instalación de Gobuster</h6>

<p><code>sudo apt-get install gobuster</code></p>

<h6>Sintaxis</h6>

<p><code>gobuster commands -flag</code> </p>
<p><code>gobuster commands -flag /wordlist domain</code></p>

<h6>Ejemplo</h6>

<p><code>gobuster dir -t 20 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt</code></p>
<p><strong>Dir</strong></p>
<p>este es el modo para enumerar los directorios del sitio web, los directorios con lo que va despues de la diagonal al terminar el nombre del sitio.</p>
<h6> Otra herramienta para la enumeración de directorios</h6>

<p><strong><a href="https://github.com/maurosoria/dirsearch">Dirsearch</a></strong> <strong>- Web path scanner</strong></p>
<p><a href="https://esgeeks.com/guia-completa-uso-dirsearch/?feed_id=5703&amp;_unique_id=6076249cc271f">Es una herramienta avanzada</a> de línea de comandos diseñada para forzar directorios y archivos en servidores web, también conocida como escáner de rutas web</p>

##  Dumpster Diving

Dumpster Diving o Trashing ** consiste en explorar la basura con el objetivo de buscar/recolectar información valiosa ** , como: 
- USB 
- Discos óptimos 
- Documentos 
- Discos duros 
- Estados de cuenta 
- Información del empleado

Hay medidas que sirven para mitigar este tipo de ataques. las cuales estan en el [[Software Tools#GDPR|GDPR]](General Data Protection Regulation), **este reglamento incluye cómo deshacer de manera eficaz y correcta la basura de una empresa u organización, asignando niveles dependiendo de su importancia.**

## Ingenieria Social 

La disciplina que consiste en **extraer datos sin que la víctima se percate** y **lograr la confianza para luego engañarlas** y **manipularlas** para el beneficio propio de quien la implementa, se le conoce como **ingeniería social.**

Consiste en aprovechar las habilidades sociales de la persona, realizando una recolección de datos activas.

### ¿Por qué funciona la ingeniería social?

Para que la ingeniería social sea efectiva, se necesita tres elementos fundamentales:

- Todos tienen **atención selectiva**
- Todos suelen **distraerse** con algo
- La **confianza**

**Las personas son el eslabón más débil**, es extremadamente **difícil de detectar cuando no existe IDS (Intrusion Detection System) para la falta de sentido de común o ignoracia.**

### ¿Qué se puede recolectar?

- Información a través de medios sociales
- Información de acceso wifi en algún establecimiento
- Complementar información
- Crear una identidad falsa
- Encontrar otros vectores de ataque

## Wpscan

wpscan es una api que permite realizar escaneos de paginas web que funcionan con Wordpress, utilizando un api-token que se consigue en su pagina web podemos realizar escaneos en paginas y que automaticamente te reporte vulneravilidades y datos cvs de las mismas 
### sintaxis
<pre>wpscan -e --url [url] --random-user-agent --api-token [token]</pre>