# Reporte de Práctica — Injection

**Plataforma:** DockerLabs
**Dificultad:** Fácil
**Autor del laboratorio:** El Pingüino de Mario
**Categoría:** SQL Injection (SQLi) y escalada de privilegios vía binario SUID
**Herramientas utilizadas:** Nmap, Navegador web, SSH

---

## 1. Objetivo

Para esta práctica se utiliza el laboratorio **Injection**, una aplicación web cuyo formulario de inicio de sesión es vulnerable a **inyección SQL (SQL Injection)**. El objetivo es comprender la anatomía de un ataque de **bypass de autenticación** mediante SQLi, explotarlo manualmente sin herramientas automatizadas, obtener credenciales válidas para acceder por **SSH** y, finalmente, escalar privilegios hasta conseguir acceso como **root**.

![Ficha del laboratorio Injection](../images/Injection/01-tarjeta-maquina-injection.png)

*Figura 1. Ficha de la práctica "Injection" en la plataforma, clasificada con dificultad **Fácil** y publicada por El Pingüino de Mario.*

---

## 2. Despliegue del laboratorio

Se levanta el contenedor correspondiente al laboratorio siguiendo el procedimiento habitual de la plataforma (script de despliegue automático), quedando la máquina disponible en la dirección **172.17.0.2**.

---

## 3. Reconocimiento (Escaneo de puertos y servicios)

Con la máquina activa, se ejecuta un análisis completo de puertos y servicios:

```bash
sudo nmap -p- -sS -sC -sV --min-rate 5000 -n -vvv -Pn 172.17.0.2
```

**Desglose de cada parte**

| Parámetro | Función |
|---|---|
| `sudo` | Ejecuta Nmap con privilegios de administrador (root), necesarios para construir y enviar paquetes TCP crudos, como los del escaneo SYN (`-sS`). |
| `nmap` | Invoca el escáner de red para descubrir hosts, puertos, servicios y versiones. |
| `-p-` | Escanea **todos los puertos TCP** (del 1 al 65535), no solo los ~1,000 más comunes por defecto. |
| `-sS` (*SYN scan* / *half-open*) | Envía un paquete SYN para probar el puerto. Si el objetivo responde SYN/ACK, lo marca como abierto y corta sin completar el *handshake* TCP completo. |
| `-sC` | Lanza los scripts NSE (Nmap Scripting Engine) de la categoría *default*. Sirve para obtener información rápida extra (títulos HTTP, certificados TLS, banners básicos). |
| `-sV` | Intenta identificar el **servicio y su versión** en los puertos abiertos (por ejemplo, Apache 2.4.x o OpenSSH 8.x) enviando sondas de reconocimiento. |
| `--min-rate 5000` | Fija un ritmo mínimo aproximado de **5,000 paquetes por segundo**. Acelera mucho el barrido en redes locales o Docker, a costa de mayor ruido y posible pérdida de paquetes en enlaces lentos. |
| `-n` | Desactiva la resolución DNS inversa (PTR), evitando demoras al intentar traducir IPs a nombres de dominio. |
| `-vvv` | Activa verbosidad alta (nivel 3): muestra en pantalla puertos abiertos conforme se encuentran, cambios de estado y avances del escaneo. |
| `-Pn` | Omite el descubrimiento previo por ping/ARP y trata la IP como activa. Útil cuando el host o firewall bloquea ICMP *echo* (ping). |
| `172.17.0.2` | Dirección IPv4 objetivo (muy habitual en contenedores Docker en red *bridge*). |

![Resultado del escaneo Nmap](../images/Injection/02-resultado-nmap-puertos.png)

*Figura 2. Resultado del escaneo: el puerto **22/tcp** expone **OpenSSH 8.9p1** sobre Ubuntu, el puerto **80/tcp** expone **Apache httpd 2.4.52 (Ubuntu)** con cookie **`PHPSESSID`** (sin la bandera `httponly`) y título HTTP **"Iniciar Sesión"**, y el puerto **3306/tcp** expone un servicio **MariaDB 10.3.23** (sin autenticar).*

Se confirma que, además del servicio SSH, la máquina expone una aplicación web en PHP con una base de datos **MariaDB** detrás, lo cual es coherente con el nombre del laboratorio y orienta la búsqueda hacia una vulnerabilidad de inyección SQL.

---

## 4. Reconocimiento de la aplicación web

Al visitar `http://172.17.0.2/` se presenta un formulario de inicio de sesión sencillo, con campos **User** y **Password**:

![Página de inicio de sesión de Injection](../images/Injection/03-pagina-login-injection.png)

*Figura 3. Formulario de inicio de sesión del laboratorio Injection, servido desde `/login...` según la pestaña activa del navegador.*

---

## 5. Fundamentos de la vulnerabilidad: SQL Injection

La **inyección SQL (SQLi)** ocurre cuando datos no confiables ingresados por el usuario se concatenan directamente dentro de una consulta a la base de datos, sin sanitización ni consultas parametrizadas. Esto permite alterar la lógica original de la sentencia SQL y ejecutar instrucciones no autorizadas.

### 5.1 Anatomía de un ataque básico (`' OR 1=1 -- -`)

Un formulario de inicio de sesión típico construye, en el servidor, una consulta similar a:

```sql
SELECT * FROM usuarios WHERE usuario = '$INPUT_USER' AND password = '$INPUT_PASS';
```

Si en el campo de usuario se introduce `admin' OR 1=1 -- -`, la consulta resultante se transforma en:

```sql
SELECT * FROM usuarios WHERE usuario = 'admin' OR 1=1 -- -' AND password = '...';
```

Cada pieza del payload cumple una función exacta:

- **`'` (comilla simple):** cierra prematuramente la cadena de texto que esperaba el código original (`'admin'`). Si la consulta usa comillas dobles, se emplea `"`.
- **`OR 1=1`:** añade una condición booleana que **siempre es verdadera**. Como el operador `OR` solo requiere que una parte sea cierta, la validación de usuario se cumple sin importar si `admin` existe o no.
- **`-- -` (comentario SQL):** anula todo el código que sigue después (incluyendo `AND password = '...'` y la comilla final sobrante), evitando un error de sintaxis.
  - *Nota sobre el espacio y el guion final:* en motores como MySQL/MariaDB, `--` exige un espacio en blanco después para ser reconocido como comentario. Agregar un tercer guion (`-- -`) asegura que los navegadores o formularios no recorten el espacio final al enviar el dato.

### 5.2 Variantes comunes de payloads

| Contexto / Objetivo | Payload de ejemplo | Cómo altera la consulta |
|---|---|---|
| **Detección de vulnerabilidad** | `' o "` | Rompe la estructura de comillas para provocar un error de sintaxis SQL visible o un comportamiento anómalo. |
| **Bypass de login (sin conocer usuario)** | `' OR '1'='1` | Evita usar `--` cerrando la comilla final de la consulta original con el último `1`. |
| **Bypass de login (usuario específico)** | `admin' -- -` | Valida el usuario `admin` y comenta directamente la verificación de contraseña. |
| **Parámetros numéricos (URL / IDs)** | `1 OR 1=1` | En URLs como `?id=1`, no hacen falta comillas porque el dato es un entero (`WHERE id = 1 OR 1=1`). |
| **Buscadores (`LIKE`)** | `%' OR 1=1 -- -` | Cierra el comodín de búsqueda (`WHERE nombre LIKE '%...'`) para volcar todos los registros ocultos. |
| **Comentarios alternativos** | `' OR 1=1 #` o `' OR 1=1 /*` | `#` funciona en MySQL; `/* ... */` abre comentarios multilínea, útiles cuando los espacios están filtrados. |

---

## 6. Explotación

Dado que no se cuenta con ningún usuario ni contraseña válidos, se coloca en el campo **User** del formulario el payload `' OR 1=1 -- -`, y cualquier valor en el campo **Password**:

![Payload de bypass de autenticación en el login](../images/Injection/04-payload-sqli-login.png)

*Figura 4. Payload `' OR 1=1 -- -` introducido en el campo **User**, con una contraseña arbitraria en el campo **Password**.*

Al enviar el formulario, la condición `OR 1=1` provoca que la consulta evalúe como verdadera para el primer registro de la tabla de usuarios, sin necesidad de conocer credenciales reales. La aplicación responde revelando el usuario y la contraseña reales almacenados:

![Mensaje de bienvenida con las credenciales reveladas](../images/Injection/05-mensaje-bienvenida-credenciales.png)

*Figura 5. La aplicación responde: **"Bienvenido Dylan! Has insertado correctamente tu contraseña: `KJSDFG789FGSDF78`"**, filtrando así credenciales válidas del sistema a raíz del *bypass* de autenticación.*

Con esto se obtienen las credenciales:

```
Usuario:    dylan
Contraseña: KJSDFG789FGSDF78
```

---

## 7. Acceso inicial por SSH

Con las credenciales obtenidas, se inicia sesión directamente por SSH:

```bash
ssh dylan@172.17.0.2
```

![Conexión SSH exitosa con el usuario dylan](../images/Injection/06-conexion-ssh-dylan.png)

*Figura 6. Inicio de sesión SSH exitoso como `dylan`, sobre un sistema **Ubuntu 22.04.4 LTS** minimizado.*

---

## 8. Escalada de privilegios

### 8.1 Enumeración de permisos

Una vez dentro, se intenta revisar los privilegios de `sudo` disponibles para el usuario, sin éxito al no estar instalada la herramienta:

```bash
sudo -l
```

Como alternativa, se buscan binarios con el bit **SUID** activo en todo el sistema:

```bash
find / -perm -4000 -ls 2>/dev/null
```

Este comando busca en todo el sistema Linux archivos ejecutables con el bit **SUID** activo, muestra sus detalles en formato largo y oculta los errores de permiso o acceso.

**Desglose pieza por pieza**

| Parte | Función |
|---|---|
| `find` | Comando estándar para recorrer directorios y localizar archivos según criterios. |
| `/` | Ruta de inicio; busca desde la raíz del sistema de archivos. |
| `-perm -4000` | Filtra archivos que tengan activado el bit **SUID** (4000 en octal), junto con otros bits compatibles (como 4755). |
| `-ls` | Muestra cada resultado en formato largo (inodo, permisos, propietario, grupo, tamaño, fecha y ruta), útil para ver de golpe binarios de root (`-rwsr-xr-x`). |
| `2>/dev/null` | Redirige la salida de error (*stderr*, descriptor 2) al dispositivo nulo para ocultar mensajes como *Permission denied*. |

![Búsqueda de binarios con bit SUID](../images/Injection/07-busqueda-binarios-suid.png)

*Figura 7. El comando `sudo -l` no está disponible en el sistema, por lo que se recurre a `find` para enumerar binarios SUID. Entre los resultados destaca **`/usr/bin/env`**, con permisos **`-rwsr-xr-x`** y propiedad de **root**.*

### 8.2 Explotación del binario SUID

Dado que `/usr/bin/env` se ejecuta con los privilegios efectivos de su propietario (root), es posible aprovecharlo para invocar un intérprete de comandos manteniendo dicha elevación mediante el parámetro `-p` (modo privilegiado):

```bash
/usr/bin/env /bin/sh -p
```

**Por qué funciona:**

- **`/usr/bin/env` con SUID:** al ejecutarse, el kernel eleva el **UID efectivo** (`euid`) del proceso al propietario del archivo (root).
- **`/bin/sh` como comando hijo:** `env` lanza el binario indicado heredando ese contexto de ejecución elevado.
- **La bandera `-p` (*privileged mode*):** evita que el shell descarte el `euid`/`egid` elevado al iniciarse, algo que muchos shells hacen por seguridad cuando detectan una discrepancia entre el UID real y el efectivo.

De esta manera, se logra obtener una sesión interactiva con privilegios de superusuario (**euid=0**) sin depender de `sudo` ni conocer la contraseña de root.

![Escalada de privilegios a root](../images/Injection/08-escalada-privilegios-root.png)

*Figura 8. Tras ejecutar el comando, `whoami` confirma acceso como **root**, completando la escalada de privilegios sobre la máquina.*

---

## 9. Resultado

Se logró comprometer por completo la máquina objetivo siguiendo la siguiente cadena de ataque:

1. **Reconocimiento** con Nmap → SSH (22), aplicación web Apache/PHP (80) y MariaDB (3306).
2. **Identificación de la vulnerabilidad**: el formulario de login concatena la entrada del usuario directamente en una consulta SQL, sin sanitización ni parametrización.
3. **Explotación manual**: el payload `' OR 1=1 -- -` en el campo de usuario fuerza el *bypass* de autenticación, haciendo que la aplicación revele las credenciales reales (`dylan` / `KJSDFG789FGSDF78`).
4. **Acceso SSH** con las credenciales obtenidas.
5. **Enumeración de privilegios**, descartando `sudo -l` (no disponible) y recurriendo a la búsqueda de binarios **SUID**.
6. **Identificación de `/usr/bin/env`** como binario SUID explotable.
7. **Escalada de privilegios a root** mediante `/usr/bin/env /bin/sh -p`, sin necesidad de contraseña de root.

## 10. Conclusión

Esta práctica demuestra, de forma muy directa, cómo una **inyección SQL de bypass de autenticación** no requiere herramientas automatizadas ni conocimiento previo de credenciales: basta con comprender la estructura de la consulta subyacente para alterar su lógica con un payload tan simple como `' OR 1=1 -- -`. El impacto se agrava porque la propia aplicación responde revelando las credenciales reales del usuario autenticado, facilitando el movimiento lateral hacia el acceso SSH. Finalmente, un binario **SUID** mal configurado (`/usr/bin/env`) permite escalar directamente a root sin necesidad de contraseña ni de la utilidad `sudo`. Como medidas de mitigación se recomienda:

- Utilizar **sentencias preparadas (prepared statements)** o un **ORM** con *binding* de parámetros en todas las consultas SQL que reciban datos de entrada del usuario, evitando la concatenación directa de variables en la consulta.
- Validar y sanear en el servidor todo dato de entrada, rechazando caracteres y patrones típicos de inyección SQL (comillas, comentarios SQL, operadores booleanos).
- **No revelar información sensible** (como contraseñas) en los mensajes de respuesta de la aplicación, ni siquiera tras un inicio de sesión "exitoso".
- Configurar la cookie de sesión (`PHPSESSID`) con las banderas **`HttpOnly`** y **`Secure`**, para dificultar su robo mediante XSS o la interceptación en tránsito.
- Restringir el acceso al servicio **MariaDB** (puerto 3306) únicamente a conexiones internas del propio servidor de aplicación, evitando exponerlo directamente a la red.
- Revisar y eliminar permisos **SUID** innecesarios sobre binarios del sistema (`find / -perm -4000`), especialmente sobre utilidades capaces de invocar un intérprete de comandos, como `env`, documentadas en **GTFOBins**.
- Aplicar el principio de **mínimo privilegio** a nivel de sistema operativo, evitando que cuentas de bajo privilegio puedan alcanzar una shell con privilegios heredados.

---

*Reporte elaborado como parte de la práctica "Injection" (Fácil).*
