# Reporte de Pentesting — Máquina "DockerLabs" (Bypass File Upload)

| Campo | Detalle |
|---|---|
| **Plataforma** | DockerLabs |
| **Máquina** | DockerLabs |
| **Dificultad** | Fácil |
| **Dirección IP objetivo** | 172.17.0.2 |
| **Tipo de prueba** | Caja negra (Black Box) |
| **Vulnerabilidad principal** | Bypass de validación de extensión en File Upload |
| **Autor** | Salvador |

![Plataforma DockerLabs](../images/dockerlabs-01-plataforma-dockerlabs-info.png)

---

## Tabla de contenido

1. [Resumen ejecutivo](#resumen-ejecutivo)
2. [Alcance y objetivos](#alcance-y-objetivos)
3. [Herramientas utilizadas](#herramientas-utilizadas)
4. [Reconocimiento](#1-reconocimiento)
5. [Enumeración web](#2-enumeración-web)
6. [Explotación — Bypass de File Upload](#3-explotación--bypass-de-file-upload)
7. [Acceso inicial](#4-acceso-inicial)
8. [Escalada de privilegios](#5-escalada-de-privilegios)
9. [Conclusiones](#conclusiones)
10. [Recomendaciones](#recomendaciones)

---

## Resumen ejecutivo

Este informe documenta el proceso de explotación realizado sobre la máquina **"DockerLabs"**, de dificultad **Fácil**, cuyo objetivo era vulnerar un formulario de **subida de archivos (File Upload)** protegido por una validación de extensión. A diferencia de un filtro típico que bloquea `.php`, esta aplicación únicamente aceptaba archivos con extensión `.zip`, por lo que fue necesario identificar, mediante fuerza bruta con **Burp Suite Intruder**, una extensión alterna capaz de eludir dicha restricción.

Se determinó que el servidor interpretaba archivos con extensión **`.phar`** como código PHP ejecutable, lo que permitió subir una *reverse shell* (`pentesterMonkey`) y obtener acceso como el usuario `www-data`. Posteriormente, un permiso `sudo` mal configurado sobre los binarios `cut` y `grep` permitió leer archivos restringidos del sistema, localizar una nota con la ubicación de la contraseña de `root` y, finalmente, escalar privilegios mediante `su root`.

## Alcance y objetivos

- Identificar los servicios expuestos por la máquina objetivo.
- Enumerar rutas y recursos de la aplicación web.
- Eludir el control de extensión del formulario de carga de archivos.
- Obtener ejecución remota de comandos y una shell interactiva.
- Escalar privilegios hasta obtener acceso como superusuario (`root`).
- Documentar el proceso completo con fines educativos y de certificación.

## Herramientas utilizadas

| Herramienta | Propósito |
|---|---|
| `nmap` | Escaneo de puertos y detección de servicios/versiones |
| `gobuster` | Enumeración de directorios y archivos web |
| `Burp Suite` (Proxy / Repeater / Intruder) | Interceptar, repetir y automatizar pruebas de bypass sobre la petición de subida |
| `pentesterMonkey` (`monkey.phar`) | Reverse shell en PHP |
| `netcat (nc)` | Recepción de la conexión reversa |
| `sudo -l`, `grep`, `find`, `cut` | Enumeración y escalada de privilegios |

## Descripción del laboratorio

Según la descripción oficial del reto:

> *"Laboratorio para aprender sobre seguridad en contenedores Docker."*

![Descripción del laboratorio](../images/dockerlabs-02-descripcion-laboratorio.png)

Se inició el laboratorio en el entorno local:

![Despliegue de la máquina en Docker](../images/dockerlabs-03-despliegue-maquina-docker.png)

---

## 1. Reconocimiento

### 1.1 Escaneo de puertos

Se realizó un escaneo completo de puertos mediante el comando:

```bash
sudo nmap -p- -sS -sC -sV -T5 -n -Pn -vvv 172.17.0.2
```

**Desglose del comando:**

| Parámetro | Función |
|---|---|
| `sudo` | Ejecuta Nmap con privilegios de administrador (root), necesario para enviar y recibir paquetes crudos en escaneos como `-sS`. |
| `nmap` | Lanza la herramienta de escaneo de red y puertos. |
| `-p-` | Revisa **todos los puertos TCP** (1–65535), no solo los más comunes. |
| `-sS` | Realiza un **TCP SYN scan**: envía un paquete SYN para detectar puertos abiertos sin completar el *handshake* TCP. |
| `-sC` | Ejecuta los **scripts NSE por defecto** para obtener información adicional de los servicios (banners, títulos web, etc.). |
| `-sV` | Intenta identificar el **nombre y versión** del servicio que escucha en cada puerto abierto. |
| `-T5` | Plantilla de tiempo más rápida/agresiva (*insane*), reduciendo esperas a costa de mayor ruido. |
| `-n` | Omite la resolución inversa de DNS, acelerando el escaneo. |
| `-Pn` | Asume que el host está activo sin hacer ping previo, útil cuando ICMP/ARP están filtrados. |
| `-vvv` | Modo muy verboso: muestra en tiempo real los avances y puertos encontrados. |
| `172.17.0.2` | Dirección IP objetivo, típica de un contenedor en la red por defecto de Docker. |

El análisis reveló un único puerto abierto: **80/tcp (HTTP)**, corriendo Apache 2.4.58 sobre Ubuntu.

![Resultado nmap - puerto 80 abierto](../images/dockerlabs-04-resultado-nmap-puerto80.png)

### 1.2 Identificación de la aplicación web

Al acceder al servicio se encontró una página que permite subir y descargar archivos, aunque sin más contexto sobre sus rutas internas.

![Página web inicial](../images/dockerlabs-05-pagina-web-inicial.png)

![Página de upload inicial](../images/dockerlabs-06-pagina-upload-inicial.png)

---

## 2. Enumeración web

Para descubrir las rutas disponibles en la aplicación se utilizó **gobuster**:

```bash
gobuster dir -u http://172.17.0.2 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php -t 40
```

**Desglose del comando:**

| Parámetro | Función |
|---|---|
| `gobuster` | Herramienta de línea de comandos para enumeración de rutas web, subdominios, *virtual hosts*, buckets en la nube y otros recursos mediante diccionarios. |
| `dir` | Selecciona el modo de enumeración de directorios y archivos en un servidor web. |
| `-u http://172.17.0.2` | Especifica la URL base sobre la que se realizarán las peticiones HTTP. |
| `-w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt` | Define la ruta del diccionario (*wordlist*) con las rutas a probar. |
| `-x php` | Anexa la extensión `.php` a cada palabra del diccionario, comprobando tanto la ruta base como `<palabra>.php`. |
| `-t 40` | Establece 40 hilos (*threads*) concurrentes para reducir el tiempo total del escaneo. |

El escaneo reveló las rutas `index.php`, `/uploads` y `machine.php` (este último, el formulario de carga de archivos).

![Resultado de gobuster](../images/dockerlabs-07-resultado-gobuster.png)

---

## 3. Explotación — Bypass de File Upload

### 3.1 Intento inicial con webshell PHP

Se intentó explotar la carga de archivos subiendo una *reverse shell* en PHP (`pentesterMonkey`), creada previamente:

![Creación de monkey.php en nano](../images/dockerlabs-08-creacion-monkey-php-nano.png)

![Archivo monkey.php creado](../images/dockerlabs-09-archivo-monkey-php-creado.png)

Al subir el archivo `.php` directamente, la aplicación rechazó la carga:

![Intento de subida de .php rechazado](../images/dockerlabs-10-intento-subida-php-rechazado.png)

![Mensaje de rechazo - solo se permite .zip](../images/dockerlabs-11-mensaje-rechazo-solo-zip.png)

El mensaje de error (`No se permite la subida de archivos que no sean .zip`) evidenció que la validación del lado del servidor se basaba **únicamente en la extensión del archivo**, no en su contenido real (*MIME type* ni *magic bytes*).

### 3.2 Interceptación y fuzzing con Burp Suite

Se interceptó la petición `POST` de subida con **Burp Suite** para analizar la respuesta del servidor y confirmar el punto de validación:

![Petición de upload interceptada en Burp Suite](../images/dockerlabs-12-burpsuite-peticion-upload-interceptada.png)

La petición se envió al módulo **Intruder** en modo *Sniper*, marcando la extensión del parámetro `filename` como posición variable y cargando una lista de extensiones candidatas (`php5`, `php2`, `php4`, `phtml`, `jpg.php`, `png.php`, `pdf.php`, `phar`, entre otras) para identificar cuál lograba eludir el filtro:

![Burp Suite Intruder - payloads de extensiones](../images/dockerlabs-13-burpsuite-intruder-payloads-extensiones.png)

Al ejecutar el ataque (*Start attack*), la extensión **`.phar`** resultó en una respuesta `200 OK` con el mensaje `El archivo monkey.phar ha sido subido correctamente`, confirmando el bypass exitoso:

![Bypass exitoso con extensión .phar](../images/dockerlabs-14-burpsuite-bypass-exitoso-phar.png)

> **Nota técnica:** los archivos `.phar` (*PHP Archive*) son interpretados y ejecutados por el motor de PHP de la misma forma que un `.php` cuando el servidor web (Apache/PHP-FPM) tiene configurado el *handler* correspondiente, lo que los convierte en un vector de bypass común frente a filtros de extensión incompletos.

---

## 4. Acceso inicial

Confirmado el bypass, se renombró el archivo localmente a `monkey.phar` y se subió a través del formulario web:

![Listado de archivos locales (monkey.phar)](../images/dockerlabs-15-listado-archivos-monkey-phar.png)

![Subida de monkey.phar mediante el formulario](../images/dockerlabs-16-subida-monkey-phar-formulario.png)

![Mensaje de subida exitosa](../images/dockerlabs-17-mensaje-subida-exitosa-phar.png)

Antes de ejecutar el archivo desde `/uploads`, se dejó una sesión de escucha activa en el puerto configurado dentro del script de la *reverse shell* (**7777**):

```bash
sudo nc -nlvp 7777
```

![Netcat en escucha](../images/dockerlabs-18-netcat-en-escucha.png)

Al acceder al archivo `monkey.phar` desde el navegador, se recibió la conexión reversa como el usuario `www-data`:

![Shell recibida como www-data](../images/dockerlabs-19-shell-recibida-www-data.png)

![Confirmación whoami - www-data](../images/dockerlabs-20-whoami-www-data.png)

---

## 5. Escalada de privilegios

### 5.1 Enumeración de permisos sudo

Con acceso al sistema, se ejecutó `sudo -l` para identificar qué comandos podía ejecutar `www-data` mediante `sudo`:

![sudo -l - permisos sobre cut y grep](../images/dockerlabs-21-sudo-l-cut-grep.png)

El resultado mostró permisos `NOPASSWD` sobre los binarios **`/usr/bin/cut`** y **`/usr/bin/grep`**, lo que permite ejecutarlos como `root` y, con ello, **leer archivos restringidos del sistema** (configuraciones, contraseñas, *hashes* o *flags* que requieran lectura como root).

### 5.2 Búsqueda de información sensible

Dado que ambos binarios solo permiten leer archivos (no escribir ni ejecutar comandos arbitrarios), se buscó el error común de los usuarios de dejar contraseñas o notas en archivos de texto, mediante:

```bash
grep -rl "txt" /var/www /home 2>/dev/null
# o bien
find / -type f -name "*.txt" 2>/dev/null
```

| Comando | Función |
|---|---|
| `grep -rl "txt" /var/www /home 2>/dev/null` | Busca de forma **recursiva** (`-r`) la cadena `txt` dentro de `/var/www` y `/home`, mostrando solo la **ruta** de los archivos coincidentes (`-l`), ocultando errores de permisos (`2>/dev/null`). Útil para localizar **qué archivos contienen cierta palabra o dato** en su interior. |
| `find / -type f -name "*.txt" 2>/dev/null` | Busca en **todo el sistema de archivos** (`/`) archivos regulares (`-type f`) cuyo nombre coincida con el patrón `*.txt`, ocultando errores de lectura (`2>/dev/null`). Útil para encontrar **archivos por su nombre o extensión**. |

La búsqueda con `find` localizó el archivo `/opt/nota.txt`:

![find localiza archivos .txt](../images/dockerlabs-22-find-archivos-txt.png)

![Directorio /opt con nota.txt](../images/dockerlabs-24-directorio-opt-nota.png)

Su contenido reveló la ubicación de la contraseña de `root`:

![Contenido de /opt/nota.txt](../images/dockerlabs-23-contenido-nota-txt.png)

> *"Protege la clave de root, se encuentra en su directorio /root/clave.txt, menos mal que nadie tiene permisos para acceder a ella."*

### 5.3 Lectura del archivo protegido mediante `cut`

Dado que `/root/clave.txt` no es accesible directamente por `www-data`, se aprovechó el permiso `NOPASSWD` sobre `cut` para leerlo con privilegios de root:

```bash
LFILE=/root/clave.txt
sudo cut -d "~" -f1 "$LFILE"
```

| Elemento | Descripción |
|---|---|
| `LFILE=/root/clave.txt` | Crea una variable de entorno/shell para evitar repetir la ruta completa en comandos largos. |
| `sudo` | Ejecuta el comando con privilegios de root, aprovechando el permiso `NOPASSWD` sobre `/usr/bin/cut`. |
| `cut` | Herramienta pensada para cortar columnas de texto de cada línea. |
| `-d "~"` | Define `~` como carácter delimitador; al no aparecer normalmente en el texto, `cut` trata cada línea completa como un único bloque sin partirla. |
| `-f1` | Selecciona el primer campo tras aplicar el delimitador, lo que en la práctica **imprime la línea completa**. |
| `"$LFILE"` | Se expande a `/root/clave.txt`, protegido entre comillas por si contuviera espacios o caracteres especiales. |

![Lectura de la clave de root mediante cut](../images/dockerlabs-25-cut-lectura-clave-root.png)

### 5.4 Escalada final a root

Con la contraseña obtenida, se ejecutó `su root` y se autenticó con la credencial recuperada, completando el compromiso total del sistema:

![Acceso final como root](../images/dockerlabs-26-acceso-root-final.png)

---

## Conclusiones

La máquina **DockerLabs** presentó una cadena de vulnerabilidades encadenadas:

1. **Validación de archivos basada únicamente en la extensión**, sin verificar el tipo MIME ni el contenido real del archivo, lo que permitió un bypass mediante la extensión `.phar`.
2. **Ejecución de archivos `.phar` como código PHP** en el servidor web, habilitando ejecución remota de comandos (RCE) a través de una reverse shell.
3. **Mala configuración de `sudo`**, al otorgar `NOPASSWD` sobre binarios de lectura (`cut`, `grep`) que permiten extraer el contenido de archivos restringidos del sistema.
4. **Almacenamiento de credenciales en texto plano** (`/root/clave.txt`), referenciadas además en una nota accesible (`/opt/nota.txt`), lo que facilitó la escalada final a `root`.

## Recomendaciones

- Validar la subida de archivos mediante **tipo MIME real y *magic bytes***, no solo por extensión, y usar listas blancas estrictas de extensiones permitidas.
- Deshabilitar la ejecución de PHP (incluyendo `.phar`, `.phtml`, `.php5`, etc.) en los directorios donde se almacenan los archivos subidos por usuarios (`/uploads`).
- Almacenar los archivos subidos fuera del *webroot* o en un volumen separado sin permisos de ejecución.
- Auditar las reglas de `sudoers`, evitando asignar `NOPASSWD` a binarios que permitan la lectura arbitraria de archivos (`cut`, `grep`, `find`, `less`, `more`, etc.); consultar [GTFOBins](https://gtfobins.github.io/) como referencia.
- Nunca almacenar contraseñas en archivos de texto plano accesibles en el sistema de archivos; usar un gestor de secretos o, como mínimo, restringir permisos y evitar notas que revelen su ubicación.
- Aplicar el principio de mínimo privilegio para el usuario de servicio web (`www-data`).
