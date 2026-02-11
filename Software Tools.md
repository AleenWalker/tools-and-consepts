
## Nmap
 ### Descripcion
 Nmap(mapeador de redes) es un software de codigo abierto que permite explorar redes y hacer auditorias de seguridad
	 ### full tcp scan and  steth (silencioso:-sS)
	 tcp scan : el protocolo tcp funciona en la capa 4 del modelo osi, este utiliza un metodo de sincronizacion llamado 3 way hadshake
		- ack(add) 
 
## Netcat
 ### Descripcion
 Netcat es una applicacion de consola de comandos que permite realizar conecciones de tipo [[Referencias#UDP | UDP]] y [[Referencias#TCP | TCP]] , ademas hacer escaneo de puertos, direcciones ip y ver que servicios estan activos 

## Telnet
### Descripcion
Telnet (Teletype Network​) es el nombre de un protocolo de red que nos permite acceder a otra máquina para manejarla remotamente como si estuviéramos sentados delante de ella. También es el nombre del programa informático que implementa el cliente.
### Problemas de seguridad
Su mayor problema es de seguridad, ya que todos los nombres de usuario y contraseñas necesarias para entrar en las máquinas viajan por la red como texto plano  (cadenas de texto sin cifrar)

Hay 3 razones principales por las que el **telnet** no se recomienda para los sistemas modernos desde el punto de vista de la seguridad:

- Los  dominios de uso general del telnet tienen varias vulnerabilidades descubiertas a lo largo de los años, y varias más que podrían aún existir.

- Telnet, por defecto, no cifra ninguno de los datos enviados sobre la conexión (contraseñas inclusive), así que es fácil interferir y grabar las comunicaciones, y utilizar la contraseña más adelante para propósitos maliciosos.

- Telnet carece de un esquema de autenticación que permita asegurar que la comunicación esté siendo realizada entre los dos anfitriones deseados, y no interceptada entre ello

## Sublist3r
Sublist3r es una herramienta basada en Python que se puede utilizar como escáner de subdominios masivo.

Realiza búsquedas sobres motores como Bing, Google, Yahoo, etc y otras fuentes de terceros como Netcraft o VirusTotal por lo que puede ser una de las herramientas más efectivas y rápidas cuando se desea realizar este tipo de enumeración.

Además, esta herramienta permite también utilizar diccionarios de palabras para realizar ataques de fuerza bruta en la búsqueda de subdominios.

## Wafw00f
La herramienta más conocida para detectar el firewall de aplicaciones web es [wafw00f](https://github.com/EnableSecurity/wafw00f.git). Wafw00f envía una solicitud HTTP al firewall de la aplicación web para identificarlo. Cuando falla el envío de solicitudes HTTP, wafw00f realiza una solicitud HTTP maliciosa. Si falla una solicitud HTTP maliciosa, wafw00f examina las solicitudes HTTP anteriores y emplea un algoritmo simple para determinar si la aplicación web [cortafuegos](https://geekflare.com/es/firewall-introduction/) reacciona a nuestros ataques.

Wafw00f no está preinstalado en las distribuciones de Kali Linux.

## Leyes y Frameworks para ciberseguridad

### GDPR 

	GDPR o General Data Protection Regulation 

son las normas que propone la comicion europea de como deberian desaserce de los materiales desechables en empresas como individuos, no son normas obligatorias pero son una buena practica para proteger data sencible 

![[GDPR image.jpg]]

### HIPAA - The Health Insurance Portability and Accountability Act
    - Protección de información de salud
### PCIDSS - Payment Card Industry Data Security Standard
    - Seguridad en pagos online para aceptar pagos con tarjeta de crédito
### ISO - International Organization for Standardization
    - Regulaciones de manufactura


## Codigos de estado http 
Un código de estado HTTP es un **mensaje que el servidor de un sitio envía al navegador para indicar si una solicitud puede ser cumplida o no**. Los códigos de estado son marcados por la W3C. Estos son embebidos en el encabezado HTTP de una página para decirle al navegador el resultado de su solicitud.

![[httpStatusCode_es.png]]