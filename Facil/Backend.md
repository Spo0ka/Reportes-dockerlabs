# Reporte de Práctica — Backend

**Plataforma:** DockerLabs
**Dificultad:** Fácil
**Autor del laboratorio:** 4bytes
**Categoría:** SQL Injection (SQLi) y escalada de privilegios vía binario SUID
**Herramientas utilizadas:** Nmap, Burp Suite, SQLmap, Nano, SSH, hashes.com

---

## 1. Objetivo

Para esta práctica se utiliza el laboratorio **Backend**, una aplicación web vulnerable a **inyección SQL (SQL Injection)** en su formulario de inicio de sesión. El objetivo es explotar dicha vulnerabilidad con **SQLmap** (por dos métodos distintos) para extraer las credenciales almacenadas en la base de datos, acceder por **SSH** con una de las cuentas obtenidas y, finalmente, escalar privilegios hasta conseguir acceso como **root**.

![Ficha del laboratorio Backend](../images/Backend/01-tarjeta-maquina-backend.png)

*Figura 1. Ficha de la práctica "Backend" en la plataforma, clasificada con dificultad **Fácil** y publicada por 4bytes.*

---

## 2. Despliegue del laboratorio

Se despliega la máquina vulnerable mediante el script de despliegue automático:

```bash
sudo bash auto_deploy.sh backend.tar
```

![Despliegue del contenedor Backend](../images/Backend/02-despliegue-maquina-dockerlabs.png)

*Figura 2. Despliegue del contenedor Docker del laboratorio Backend. La herramienta asigna la dirección **172.17.0.2** como IP de la máquina objetivo.*

---

## 3. Reconocimiento (Escaneo de puertos y servicios)

Se realiza un escaneo completo de puertos con Nmap:

```bash
sudo nmap -p- -sS -sC -sV --min-rate 5000 -Pn -n -vvv 172.17.0.2
```

**Explicación de cada parámetro:**

| Parámetro | Función |
|---|---|
| `sudo` | Otorga privilegios de administrador para enviar paquetes crudos necesarios en el escaneo SYN. |
| `nmap` | Ejecutable de la herramienta de escaneo de red. |
| `-p-` | Revisa los **65,535 puertos TCP** (del 1 al 65535), en lugar de solo el top 1,000. |
| `-sS` | Escaneo SYN (*half-open*): envía SYN, espera SYN/ACK y corta sin completar el *handshake* TCP. |
| `-sC` | Ejecuta los scripts NSE por defecto (útil para banners, títulos HTTP y comprobaciones básicas). |
| `-sV` | Sondea los puertos abiertos para identificar software y versión aproximada. |
| `--min-rate 5000` | Pide a Nmap que intente mantener una tasa mínima de 5,000 paquetes por segundo. |
| `-Pn` | Omite el descubrimiento previo de host y asume que la IP está activa. |
| `-n` | Desactiva la resolución DNS inversa para acelerar el escaneo. |
| `-vvv` | Máxima verbosidad: imprime hallazgos y progreso mientras corre. |
| `172.17.0.2` | Dirección IP objetivo del contenedor. |

![Inicio del escaneo Nmap](../images/Backend/03-escaneo-nmap-inicio.png)

*Figura 3. Lanzamiento del escaneo contra **172.17.0.2**, con carga de 158 scripts NSE para el sondeo.*

![Resultado del escaneo Nmap](../images/Backend/04-resultado-nmap-puertos.png)

*Figura 4. Resultado del escaneo: el puerto **22/tcp** expone **OpenSSH 9.2p1** sobre Debian y el puerto **80/tcp** expone un servidor **Apache httpd 2.4.68 (Debian)**, con el título HTTP **"test page"**.*

Se confirma que el laboratorio tiene abiertos el puerto **80 (http)** y el puerto **22 (ssh)**, por lo que toda la superficie de ataque inicial se concentra en la aplicación web.

---

## 4. Reconocimiento de la aplicación web

Al visitar `http://172.17.0.2/` se encuentra una página de aviso **"Under Development"**, con un menú de navegación que incluye las opciones **Home Page** y **Login**:

![Página principal en construcción](../images/Backend/05-pagina-under-development.png)

*Figura 5. Página principal de Backend, mostrando el aviso "Under Development" y el acceso al formulario de inicio de sesión.*

Se accede a `http://172.17.0.2/login.html` y se intenta iniciar sesión con credenciales de prueba (`Salva` / `salva`), sin importar el resultado: el objetivo real es observar el comportamiento de la petición:

![Formulario de inicio de sesión](../images/Backend/06-formulario-login-salva.png)

*Figura 6. Formulario de inicio de sesión de Backend, con las credenciales de prueba ingresadas.*

![Mensaje de credenciales incorrectas](../images/Backend/07-mensaje-wrong-credentials.png)

*Figura 7. Respuesta del servidor: **"Wrong credentials"**, confirmando que el formulario procesa la autenticación en el backend.*

---

## 5. Identificación de la vulnerabilidad

Para analizar en detalle qué ocurre con la petición de inicio de sesión, se intercepta el tráfico con **Burp Suite**:

![Petición de login interceptada en Burp Suite](../images/Backend/08-burpsuite-request-login.png)

*Figura 8. Petición `POST /login.php` capturada en Burp Suite, enviada como `application/x-www-form-urlencoded` con los parámetros `username` y `password`, junto con las cookies `XSRF-TOKEN` y `laravel-session` propias del framework **Laravel**.*

Se copia el contenido completo de la petición y se guarda en un archivo de texto llamado `peticion.txt`, que servirá de base para automatizar la explotación con SQLmap:

![Creación del archivo peticion.txt en Nano](../images/Backend/09-nano-archivo-peticion-txt.png)

*Figura 9. Contenido de `peticion.txt`: método, cabeceras, cookies y el cuerpo `username=Salva&password=salva`, listo para ser usado por SQLmap.*

Dado que el formulario podría ser vulnerable a **inyección SQL**, se procede a automatizar la detección y explotación con **SQLmap**, empleando dos métodos distintos para fines didácticos: uno apoyado en la petición capturada con Burp Suite, y otro directamente contra la URL del formulario.

---

## 6. Explotación — Método 1: SQLmap con petición de Burp Suite

### 6.1 Enumeración de bases de datos

Con la petición ya guardada, se ejecuta SQLmap indicándole que la cargue desde el archivo:

```bash
sqlmap -r peticion.txt --dbs --batch
```

**Qué hace en resumen**

Automatiza la detección y enumeración de bases de datos ante un posible **SQL Injection**, tomando como base una petición HTTP guardada en archivo (exportada desde Burp Suite) y respondiendo automáticamente las preguntas interactivas con los valores por defecto.

**Desglose rápido**

| Parte | Función |
|---|---|
| `sqlmap` | Herramienta de auditoría para detectar y explotar vulnerabilidades SQLi. |
| `-r peticion.txt` | Carga la petición HTTP completa (método, ruta, cabeceras, cookies y cuerpo) desde un archivo de texto. |
| `--dbs` | Solicita enumerar los nombres de las bases de datos disponibles si el objetivo resulta vulnerable y los permisos lo permiten. |
| `--batch` | Ejecuta en modo no interactivo (acepta opciones por defecto sin pausas). |

![Inicio de SQLmap con la petición cargada](../images/Backend/10-sqlmap-banner-inicio-dbs.png)

*Figura 10. SQLmap cargando `peticion.txt` e iniciando el proceso de detección de la inyección.*

![Bases de datos enumeradas por SQLmap](../images/Backend/11-sqlmap-resultado-dbs.png)

*Figura 11. SQLmap confirma que el motor de base de datos es **MySQL ≥ 5.1 (MariaDB fork)** y enumera cinco bases de datos disponibles, entre ellas **`users`**, la de mayor interés para la explotación.*

### 6.2 Enumeración de columnas

Dentro de las bases de datos obtenidas, la más interesante es `users`. Para revisar sus tablas y columnas se ejecuta:

```bash
sqlmap -r peticion.txt --batch -D users --columns
```

**Qué hace en resumen**

Continúa el flujo de enumeración por **SQL Injection** y le pide a SQLmap que **liste las columnas** de las tablas dentro de la base de datos `users`, reutilizando la petición HTTP guardada en `peticion.txt` en modo no interactivo.

**Desglose rápido**

| Parte | Función |
|---|---|
| `sqlmap` | Herramienta de auditoría para detectar y explotar vulnerabilidades SQLi. |
| `-r peticion.txt` | Carga la petición HTTP completa (cabeceras, cookies, parámetros y cuerpo) desde archivo. |
| `--batch` | Responde automáticamente las preguntas interactivas con los valores por defecto. |
| `-D users` | Selecciona la base de datos objetivo `users`. |
| `--columns` | Solicita enumerar los nombres (y tipos) de las columnas en esa base de datos. |

![Banner de SQLmap enumerando columnas](../images/Backend/12-sqlmap-banner-columns.png)

*Figura 12. Segunda ejecución de SQLmap, ahora enfocada en enumerar las columnas de la base de datos `users`.*

![Columnas de la tabla usuarios](../images/Backend/13-sqlmap-resultado-columns-usuarios.png)

*Figura 13. SQLmap identifica la tabla **`usuarios`** dentro de la base `users`, con tres columnas: **`id`**, **`username`** y **`password`**.*

### 6.3 Extracción de credenciales

Con la tabla y columnas identificadas, se procede a extraer los registros almacenados:

```bash
sqlmap -r peticion.txt --batch -D users -T usuarios -C id,password,username --dump
```

![Credenciales extraídas de la tabla usuarios](../images/Backend/14-sqlmap-dump-credenciales.png)

*Figura 14. Volcado de la tabla `usuarios`, con tres cuentas registradas: **`paco`** (`$paco$123`), **`pepe`** (`P123pepe3456P`) y **`juan`** (`jjuuaann123`). Con estas credenciales ya es posible iniciar el proceso de escalada de privilegios, pero antes se valida el método alternativo de explotación.*

---

## 7. Explotación — Método 2: SQLmap con `--forms` (sin Burp Suite)

Como alternativa al uso de una petición capturada manualmente, SQLmap puede apuntar directamente a la URL del formulario de login y detectar los campos por sí mismo:

```bash
sqlmap --url http://172.17.0.2/login.html --forms --dbs --batch
```

**Desglose rápido**

| Parte | Función |
|---|---|
| `--url http://172.17.0.2/login.html` | Define el objetivo directo en lugar de cargar encabezados/cuerpo desde un archivo. |
| `--forms` | Le pide a SQLmap que analice el HTML de la respuesta y pruebe los formularios encontrados (inputs, método GET/POST, acción). |
| `--dbs` | Enumera las bases de datos si detecta un punto vulnerable y hay permisos. |
| `--batch` | Responde preguntas interactivas con valores por defecto sin pausas. |

**Cuándo conviene frente a `-r peticion.txt`**

- **Útil con `--forms`:** formularios sencillos sin sesión previa, o cuando se busca una prueba rápida desde una página de entrada.
- **Mejor con `-r peticion.txt`:** *endpoints* que exigen cookies de sesión activas, tokens/cabeceras personalizadas, peticiones PUT/DELETE o cuerpos JSON/XML que `--forms` no arma bien por sí solo.

> **Limitación típica en `/login.html`:** si la página es solo estática y el `action` del formulario apunta a otro *endpoint* (por ejemplo, `/api/login` o `login.php`), `--forms` seguirá esa ruta; si el envío depende de JavaScript (*fetch*/SPA) o de haber iniciado sesión antes, suele fallar hasta capturar la petición real con un proxy y usar `-r`.

![Bases de datos enumeradas con --forms](../images/Backend/15-sqlmap-forms-resultado-dbs.png)

*Figura 15. SQLmap detecta y explota la inyección directamente desde el formulario de `/login.html`, confirmando el *payload* `username=Salva' AND (SELECT 89/1 FROM ...` y reobteniendo las mismas cinco bases de datos, incluida `users`.*

El proceso continúa de forma idéntica al método 1, cambiando únicamente el origen de la petición (`peticion.txt` por la URL):

```bash
sqlmap --url http://172.17.0.2/login.html --forms --batch -D users -T usuarios --columns
```

**Desglose del comando actualizado**

| Parte | Función |
|---|---|
| `sqlmap` | Herramienta automatizada para detectar y explotar vulnerabilidades SQLi. |
| `--url http://172.17.0.2/login.html` | Objetivo directo sin usar un archivo de petición cruda (`-r`). |
| `--forms` | Detecta y prueba los formularios HTML presentes en la página. |
| `--batch` | Responde preguntas automáticamente con los valores por defecto. |
| `-D users` | Selecciona la base de datos `users`. |
| `-T usuarios` | Acota la enumeración a la tabla `usuarios` (evita escanear otras tablas de la BD). |
| `--columns` | Lista los nombres y tipos de columna de esa tabla. |

![Columnas enumeradas con --forms](../images/Backend/16-sqlmap-forms-resultado-columns.png)

*Figura 16. SQLmap reobtiene la tabla `usuarios` y sus tres columnas (`id`, `username`, `password`) usando únicamente la URL del formulario, sin depender de una petición exportada manualmente.*

Finalmente, para extraer los registros con este método se emplea:

```bash
sqlmap --url http://172.17.0.2/login.html --forms --batch -D users -T usuarios -C id,password,username --dump
```

**Desglose del comando correcto**

| Parte | Función |
|---|---|
| `sqlmap` | Herramienta automatizada para detectar y explotar vulnerabilidades SQLi. |
| `--url http://172.17.0.2/login.html` | Define el objetivo directo sin depender de un archivo de petición guardada (`-r`). |
| `--forms` | Localiza y prueba los formularios HTML presentes en la respuesta de esa URL. |
| `--batch` | Modo no interactivo: acepta las respuestas por defecto sin pausar la ejecución. |
| `-D users` | Selecciona la base de datos objetivo (`users`). |
| `-T usuarios` | Selecciona la tabla objetivo (`usuarios`). |
| `-C id,password,username` | Acota la extracción a esas tres columnas específicas. |
| `--dump` | Vuelca y muestra los datos almacenados en las columnas indicadas. |

El resultado es idéntico al obtenido con el primer método (Figura 14): las mismas tres cuentas (`paco`, `pepe`, `juan`) con sus respectivas contraseñas en texto plano.

---

## 8. Acceso inicial por SSH

Al probar las credenciales obtenidas, se logra acceder por SSH con la cuenta de **pepe**:

```bash
ssh pepe@172.17.0.2
```

![Conexión SSH exitosa con el usuario pepe](../images/Backend/17-conexion-ssh-pepe.png)

*Figura 17. Primer inicio de sesión SSH como `pepe`, aceptando la huella del host y autenticando con la contraseña obtenida del volcado de la base de datos.*

---

## 9. Escalada de privilegios

### 9.1 Búsqueda de binarios con permisos SUID

Una vez dentro, se investigan los permisos disponibles para este usuario, buscando binarios con el bit **SUID** activado:

```bash
find / -perm -4000 -ls 2>/dev/null
```

**Desglose rápido**

| Parte | Función |
|---|---|
| `find` | Busca archivos y directorios en el sistema de archivos. |
| `/` | Inicia la búsqueda desde el directorio raíz (todo el sistema). |
| `-perm -4000` | Filtra archivos que tengan activado el bit **SUID** (permiso 4000, que ejecuta el binario con los permisos del propietario — a menudo root). |
| `-ls` | Muestra cada resultado en formato detallado tipo `ls -dils` (inodo, bloques, permisos, propietario, grupo, tamaño, fecha y ruta). |
| `2>/dev/null` | Descarta los mensajes de error (como *Permission denied*) enviándolos al nulo para limpiar la salida. |

![Búsqueda de binarios con bit SUID](../images/Backend/18-busqueda-binarios-suid.png)

*Figura 18. Entre los binarios con SUID se observa que **`/usr/bin/grep`** (y también `/usr/bin/ls`) tiene el permiso activado — un binario utilitario que, al correr con privilegios de root, puede leer cualquier archivo del sistema sin restricción.*

### 9.2 Localización y lectura del archivo de credenciales

Al explorar el directorio `/root`, se detecta un archivo con el nombre **`pass.hash`**:

```bash
ls -la /root
```

![Listado del directorio /root](../images/Backend/19-listado-directorio-root-pass-hash.png)

*Figura 19. El listado de `/root` revela el archivo **`pass.hash`**, con permisos de lectura para "otros" (`-rw-r--r--`).*

Gracias al bit SUID sobre `grep`, es posible leer su contenido sin necesidad de privilegios de root:

```bash
grep '' /root/pass.hash
```

![Lectura del archivo pass.hash con grep](../images/Backend/20-lectura-pass-hash-con-grep.png)

*Figura 20. Al ejecutar `grep` (con SUID activo) sobre `/root/pass.hash`, se obtiene el hash **`e43833c4c9d5ac444e16bb94715a75e4`**.*

### 9.3 Descifrado del hash y escalada a root

Dado que el valor obtenido corresponde a un hash (no a una contraseña en texto plano), se utiliza un servicio en línea de descifrado de hashes:

```
https://hashes.com
```

![Descifrado del hash en hashes.com](../images/Backend/21-hashescom-password-descifrado.png)

*Figura 21. El servicio **hashes.com** identifica el hash como **MD5** y revela la contraseña en texto plano: **`spongebob34`**.*

Con esta contraseña, se cambia de usuario a **root**:

```bash
su root
```

![Escalada de privilegios a root](../images/Backend/22-escalada-privilegios-root.png)

*Figura 22. Tras ingresar la contraseña descifrada, `whoami` confirma acceso como **root**, completando la escalada de privilegios sobre la máquina.*

---

## 10. Resultado

Se logró comprometer por completo la máquina objetivo siguiendo la siguiente cadena de ataque:

1. **Reconocimiento** con Nmap → SSH (22) y aplicación web Apache/PHP sobre Laravel (80).
2. **Identificación de la vulnerabilidad**: el formulario `POST /login.php` resulta vulnerable a **SQL Injection** en los parámetros `username`/`password`.
3. **Explotación (Método 1)**: con SQLmap y una petición capturada en Burp Suite (`-r peticion.txt`) se enumeran bases de datos, tablas, columnas y se extraen credenciales en texto plano.
4. **Explotación (Método 2)**: se repite el mismo flujo apuntando directamente a la URL del formulario con `--forms`, sin depender de un proxy intermediario, obteniendo el mismo resultado.
5. **Acceso SSH** con una de las cuentas obtenidas del volcado (`pepe`).
6. **Enumeración de binarios SUID**, identificando `/usr/bin/grep` como vector de lectura privilegiada de archivos.
7. **Lectura de `/root/pass.hash`** mediante el `grep` con SUID, obteniendo un hash MD5.
8. **Descifrado del hash** en un servicio en línea, obteniendo la contraseña de root en texto plano.
9. **Escalada de privilegios a root** mediante `su root` con la contraseña descifrada.

## 11. Conclusión

Esta práctica ilustra de forma muy clara el impacto en cadena de una **inyección SQL no mitigada**: desde un simple formulario de login es posible enumerar y extraer la base de datos completa de usuarios, sin necesidad de explotar ninguna otra vulnerabilidad previa, y usando dos enfoques distintos (con y sin proxy intermediario) que llevan al mismo resultado. Posteriormente, un binario con permisos **SUID** mal configurado (`/usr/bin/grep`) permite leer archivos restringidos del sistema, exponiendo un hash de contraseña que termina por comprometer la cuenta de **root**. Como medidas de mitigación se recomienda:

- Utilizar **sentencias preparadas (prepared statements)** o un **ORM** con *binding* de parámetros en todas las consultas SQL que reciban datos de entrada del usuario, evitando la concatenación directa de variables en la consulta.
- Validar y sanear en el servidor todo dato de entrada (usuario y contraseña), rechazando caracteres y patrones típicos de inyección SQL.
- Implementar un **WAF (Web Application Firewall)** o reglas de detección que identifiquen patrones de inyección SQL en las peticiones entrantes.
- **No almacenar contraseñas en archivos de texto plano o con hashes débiles** (como MD5 sin *salt*); emplear algoritmos robustos orientados a contraseñas, como **bcrypt**, **scrypt** o **Argon2**.
- Revisar y eliminar permisos **SUID** innecesarios sobre binarios del sistema (`find / -perm -4000`), especialmente sobre utilidades de lectura de archivos como `grep`, `cat`, `less`, `more`, entre otras documentadas en **GTFOBins**.
- Restringir los permisos de archivos sensibles (como `pass.hash`) para que solo sean legibles por su propietario (`chmod 600`), eliminando el acceso de lectura para "otros".
- Aplicar el principio de **mínimo privilegio** a nivel de sistema operativo y de base de datos, limitando los permisos de la cuenta que utiliza la aplicación web para conectarse a MySQL.

---

*Reporte elaborado como parte de la práctica "Backend" (Fácil).*
