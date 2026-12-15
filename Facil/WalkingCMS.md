# Reporte de Práctica — WalkingCMS

**Plataforma:** TheHackersLabs (DockerLabs)
**Dificultad:** Fácil
**Autor del laboratorio:** El Pingüino de Mario
**Categoría:** Enumeración de usuarios y plugins en WordPress
**Herramientas utilizadas:** Gobuster, Wappalyzer, WPScan, revshells.com (PHP PentestMonkey), Netcat, plugin "File Manager"

---

## 1. Objetivo

Para esta práctica se utiliza el laboratorio **WalkingCMS**, enfocado en la **enumeración de usuarios y plugins en WordPress**. El objetivo es identificar el CMS en uso, enumerar usuarios válidos, obtener credenciales de acceso al panel de administración, lograr ejecución remota de comandos a través del propio panel y, finalmente, escalar privilegios hasta obtener acceso como **root**.

![Ficha del laboratorio WalkingCMS](../images/WalkingCMS/walkingcms_ficha_laboratorio.png)

*Figura 1. Ficha de la práctica "WalkingCMS" en la plataforma, clasificada con dificultad **Fácil** y publicada por El Pingüino de Mario.*

---

## 2. Despliegue del laboratorio

Se despliega la máquina vulnerable mediante el script de despliegue automático:

```bash
sudo bash auto_deploy.sh walkingcms.tar
```

![Despliegue del contenedor WalkingCMS](../images/WalkingCMS/walkingcms_despliegue_contenedor.png)

*Figura 2. Despliegue del contenedor Docker del laboratorio. Se obtiene la dirección IP asignada: **172.17.0.2**.*

Al visitar la IP directamente, se encuentra una página por defecto de Apache2 sobre Debian, sin mayor información aparente:

![Página Apache por defecto](../images/WalkingCMS/walkingcms_pagina_apache_default.png)

*Figura 3. Página de bienvenida por defecto de Apache2 en Debian, visualmente idéntica a la de muchas instalaciones recién configuradas.*

---

## 3. Reconocimiento (Enumeración de directorios)

Dado que la página principal no revela información útil, se aplica una búsqueda de rutas y subdirectorios ocultos con **Gobuster**:

```bash
gobuster dir -u http://172.17.0.2/ -w /usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-lowercase-2.3-medium.txt -x php,py,bak,txt --exclude-length 10701
```

- **`-u http://172.17.0.2/`**: URL base del objetivo.
- **`-w .../DirBuster-2007_directory-list-lowercase-2.3-medium.txt`**: diccionario de rutas de SecLists, más extenso que `common.txt`.
- **`-x php,py,bak,txt`**: añade estas extensiones a cada palabra del diccionario.
- **`--exclude-length 10701`**: ignora respuestas de 10701 bytes, correspondientes a la página por defecto de Apache (falso positivo).

![Gobuster encuentra el directorio wordpress](../images/WalkingCMS/walkingcms_gobuster_directorio_wordpress.png)

*Figura 4. Gobuster identifica el directorio **`/wordpress/`** (HTTP 301, redirección), revelando que el sitio real corre sobre **WordPress**.*

Al acceder a dicha ruta se confirma una instalación de WordPress recién inicializada:

![Página inicial de WordPress](../images/WalkingCMS/walkingcms_pagina_wordpress_inicial.png)

*Figura 5. Página de inicio del blog "Web Invulnerable" sobre WordPress, con la entrada de bienvenida por defecto ("¡Hola, mundo!").*

---

## 4. Identificación de la versión de WordPress

Para conocer la versión exacta del CMS se recurre a dos métodos complementarios: la extensión de navegador **Wappalyzer** y la revisión manual del código fuente.

![Detección de tecnologías con Wappalyzer](../images/WalkingCMS/walkingcms_wappalyzer_tecnologias.png)

*Figura 6. Wappalyzer identifica **WordPress 7.2**, lenguaje **PHP**, base de datos **MySQL** y el tema **Twenty Twenty-Two**.*

De forma alternativa, revisando el código fuente de la página se localiza la etiqueta meta `generator`, que expone directamente la versión del CMS:

![Etiqueta generator en el código fuente](../images/WalkingCMS/walkingcms_codigo_fuente_generator.png)

*Figura 7. La etiqueta `<meta name="generator" content="WordPress 7.2" />` confirma, sin depender de herramientas externas, la versión exacta instalada.*

---

## 5. Exposición de rutas sensibles

Durante la exploración manual se identifican dos rutas típicas de WordPress que, si están expuestas sin protección adicional, representan un riesgo:

- **`/wordpress/xmlrpc.php`**: habilita la API XML-RPC, utilizada históricamente para ataques de fuerza bruta amplificados (*pingback*) y denegación de servicio (DDoS).
- **`/wordpress/wp-cron.php`**: cada visita a esta ruta consume recursos del servicio, ya que dispara las tareas programadas internas de WordPress.

![xmlrpc.php expuesto](../images/WalkingCMS/walkingcms_xmlrpc_expuesto.png)

*Figura 8. El endpoint `xmlrpc.php` responde activo, confirmando que acepta peticiones POST y por tanto es un vector potencial de fuerza bruta/DoS.*

![wp-cron.php expuesto](../images/WalkingCMS/walkingcms_wpcron_expuesto.png)

*Figura 9. La ruta `wp-cron.php` es accesible públicamente, lo que permite a un atacante forzar el consumo de recursos del servidor con peticiones repetidas.*

---

## 6. Escaneo automatizado con WPScan

**WPScan** es un escáner de seguridad de línea de comandos (CLI), de código abierto y escrito en Ruby, diseñado específicamente para auditar sitios WordPress. Analiza el sitio de forma externa ("caja negra") para detectar la versión del núcleo, plugins, temas, usuarios expuestos y archivos sensibles, contrastándolos contra una base de datos de vulnerabilidades conocidas.

```bash
wpscan --url http://172.17.0.2/wordpress/ -e u,p
```

- **`wpscan`**: invoca la herramienta.
- **`--url http://172.17.0.2/wordpress/`**: dirección del objetivo; `/wordpress/` es el subdirectorio de la instalación.
- **`-e u,p`** (abreviatura de `--enumerate u,p`): ordena a WPScan enumerar:
  - **`u` (users):** nombres de usuario existentes (vía autores en entradas, feeds o la API REST de WordPress).
  - **`p` (plugins):** plugins instalados y detectables.

![Banner de WPScan](../images/WalkingCMS/walkingcms_wpscan_banner.png)

*Figura 10. Ejecución de WPScan v4.1.0 contra la instalación de WordPress del laboratorio.*

![Hallazgos de rutas sensibles por WPScan](../images/WalkingCMS/walkingcms_wpscan_rutas_sensibles.png)

*Figura 11. WPScan confirma de forma automatizada lo observado manualmente: XML-RPC habilitado, el archivo `readme.html` expuesto (revela versión) y WP-Cron externo accesible, con referencias a cada riesgo asociado.*

![Enumeración del usuario mario](../images/WalkingCMS/walkingcms_wpscan_usuario_mario.png)

*Figura 12. Tras identificar 1 plugin, WPScan enumera usuarios mediante el generador RSS (detección pasiva) y fuerza bruta de IDs de autor, confirmando la existencia del usuario **mario**.*

---

## 7. Confirmación manual de usuarios (Author ID Enumeration)

Esta vulnerabilidad clásica de WordPress permite confirmar nombres de usuario accediendo a URLs del tipo `?author=<id>`, las cuales redirigen a la página pública del autor correspondiente:

```
http://172.17.0.2/wordpress/?author=1
```

![Confirmación del usuario mario vía author ID](../images/WalkingCMS/walkingcms_author_enum_mario.png)

*Figura 13. La petición a `?author=1` redirige a `/index.php/author/mario/`, confirmando de forma independiente que el usuario **mario** existe en el sistema.*

---

## 8. Localización del panel de acceso y confirmación del usuario

Dado que existen usuarios, debe existir también un punto de inicio de sesión. Se prueban las rutas habituales de WordPress:

```
http://172.17.0.2/wordpress/wp-admin
http://172.17.0.2/wordpress/wp-login.php
```

![Formulario de inicio de sesión de WordPress](../images/WalkingCMS/walkingcms_wplogin_formulario.png)

*Figura 14. Formulario estándar de acceso (`wp-login.php`) de WordPress.*

Al intentar autenticarse con el usuario `mario` y una contraseña incorrecta, el propio mensaje de error de WordPress confirma que el nombre de usuario es válido:

![Error que confirma la existencia del usuario mario](../images/WalkingCMS/walkingcms_wplogin_error_confirma_usuario.png)

*Figura 15. El mensaje **"la contraseña que has introducido para el nombre de usuario mario no es correcta"** confirma la existencia de la cuenta, sin revelar aún la contraseña.*

---

## 9. Ataque de fuerza bruta a la contraseña

Con el nombre de usuario confirmado, se realiza un ataque de fuerza bruta dirigido usando el propio WPScan contra el usuario `mario`:

```bash
wpscan --url http://172.17.0.2/wordpress/ -U mario -P /usr/share/wordlists/rockyou.txt
```

![Fuerza bruta exitosa sobre el usuario mario](../images/WalkingCMS/walkingcms_wpscan_fuerza_bruta_password.png)

*Figura 16. WPScan realiza el ataque de contraseña contra XML-RPC y reporta **[SUCCESS] - mario / love**, encontrando la contraseña válida en poco más de 50 segundos.*

---

## 10. Acceso al panel de administración

Con las credenciales `mario` / `love` se inicia sesión exitosamente en el panel de WordPress:

![Acceso exitoso al panel de WordPress](../images/WalkingCMS/walkingcms_acceso_panel_wordpress.png)

*Figura 17. Escritorio de administración de WordPress tras el inicio de sesión, confirmando acceso total al backend del sitio.*

---

## 11. Ejecución remota de comandos vía plugin malicioso

Teniendo acceso al panel interno, se aprovecha esta posición para subir un *payload* de shell inversa en PHP conocido como **PHP PentestMonkey**, generado mediante la herramienta online [revshells.com](https://www.revshells.com/):

![Generador de reverse shell](../images/WalkingCMS/walkingcms_generador_reverse_shell.png)

*Figura 18. Generación del payload "PHP PentestMonkey" configurado con la IP del atacante (`192.168.1.64`) y el puerto `7777`, junto con el comando del listener correspondiente (`nc -lvnp 7777`).*

Para poder editar archivos `.php` del sitio desde el propio panel, se instala el plugin **File Manager**:

![Búsqueda del plugin File Manager](../images/WalkingCMS/walkingcms_plugin_file_manager_busqueda.png)

*Figura 19. Búsqueda e instalación del plugin "File Manager" desde el repositorio oficial de plugins de WordPress.*

Una vez activo, el plugin permite navegar la estructura de archivos de la instalación:

![Explorador de archivos del plugin](../images/WalkingCMS/walkingcms_file_manager_explorador.png)

*Figura 20. Vista del explorador de archivos dentro de `wp-content/`, con permisos de lectura y escritura sobre todo el contenido.*

Se edita un archivo `.php` existente (`wp-content/index.php`) reemplazando su contenido por el payload de shell inversa generado previamente:

![Edición del archivo index.php con el payload](../images/WalkingCMS/walkingcms_edicion_index_php_payload.png)

*Figura 21. Editor integrado del plugin File Manager, mostrando el código del payload de shell inversa ya insertado dentro de `index.php`.*

![Confirmación de la ruta del archivo modificado](../images/WalkingCMS/walkingcms_info_archivo_index_php.png)

*Figura 22. Información del archivo modificado: `wordpress/wp-content/index.php`, la ruta que deberá visitarse para disparar el payload.*

Antes de activar el payload, se prepara Kali para quedar a la escucha en el puerto configurado:

```bash
nc -lvnp 7777
```

![Listener de Netcat en espera](../images/WalkingCMS/walkingcms_listener_netcat.png)

*Figura 23. Netcat a la escucha en el puerto 7777, esperando la conexión entrante del payload.*

Finalmente, se visita la URL del archivo modificado para ejecutar el código PHP inyectado:

```
http://172.17.0.2/wordpress/wp-content/index.php
```

![Visita a la URL que dispara la shell](../images/WalkingCMS/walkingcms_visita_url_disparo_shell.png)

*Figura 24. Al visitar la ruta del archivo modificado, el servidor ejecuta el payload PHP y establece conexión con el listener.*

![Shell obtenida como www-data](../images/WalkingCMS/walkingcms_shell_www_data_obtenida.png)

*Figura 25. El listener de Netcat recibe la conexión entrante desde 172.17.0.2, obteniendo una shell como el usuario del servicio web **www-data**.*

---

## 12. Estabilización de la shell interactiva (TTY)

Antes de enumerar o escalar privilegios, conviene convertir la shell básica obtenida en una terminal interactiva completa, para poder usar `Ctrl+C`, autocompletado, historial y programas interactivos sin romper la sesión. El procedimiento no forma parte de la escalada en sí, sino de su preparación:

1. **Crear una pseudo-terminal en el objetivo:**

   ```bash
   script /dev/null -c bash
   ```

   ![Creación de pseudo-terminal con script](../images/WalkingCMS/walkingcms_pty_script_bash.png)

   *Figura 26. Ejecución de `script /dev/null -c bash` dentro de la shell remota para generar una pseudo-terminal completa.*

2. **Suspender el proceso en la terminal local:** `Ctrl + Z`, para volver al prompt de la máquina atacante.

3. **Ajustar la terminal local y traer la sesión al frente:**

   ```bash
   stty raw -echo; fg
   reset
   export TERM=xterm
   export SHELL=bash
   ```

   ![Ajuste final de la TTY](../images/WalkingCMS/walkingcms_estabilizacion_tty.png)

   *Figura 27. Secuencia completa de estabilización: ajuste de la terminal local (`stty raw -echo; fg`), reinicio de la visualización (`reset`) y configuración de las variables de entorno `TERM` y `SHELL`.*

---

## 13. Escalada de privilegios

Con la TTY ya estabilizada, se procede a enumerar vectores de escalada de privilegios. Se inicia por la búsqueda de binarios con el bit **SUID** activado:

```bash
find / -perm -4000 2>/dev/null
```

- **`find /`**: busca en todo el árbol de directorios del sistema a partir de la raíz.
- **`-perm -4000`**: filtra por el bit **4000** (SUID) en notación octal; el guion inicial indica "que tenga al menos estos bits activados".
- **`2>/dev/null`**: descarta los mensajes de error (`Permission denied`) que surgen al recorrer `/` como usuario sin privilegios (`www-data`).

Cuando un binario tiene el bit **SUID** activado, al ejecutarse corre con los privilegios de su **propietario** (y no necesariamente los del usuario que lo invoca). Si el propietario es `root`, cualquier usuario capaz de ejecutar ese binario puede hacerlo temporalmente en contexto root; por ello, en auditorías de escalada de privilegios se revisa esta lista contra referencias como **GTFOBins**.

![Búsqueda de binarios SUID](../images/WalkingCMS/walkingcms_find_suid_binarios.png)

*Figura 28. Listado de binarios con bit SUID activo. Entre los resultados destaca **`/usr/bin/env`**, un binario catalogado en GTFOBins como vector de escalada cuando tiene este permiso.*

Se aprovecha dicho binario para escalar privilegios:

```bash
/usr/bin/env /bin/sh -p
```

- **`/usr/bin/env`**: ejecuta otro programa en un entorno controlado; al usar la ruta completa se evita depender del orden de `PATH`.
- **`/bin/sh`**: shell estándar POSIX del sistema.
- **`-p`** (*privileged mode*): indica al shell que **no descarte los privilegios efectivos** (EUID/EGID) aunque el UID real sea distinto. Por seguridad, muchos shells bajan sus privilegios efectivos al del usuario real al iniciarse; `-p` evita esa degradación.

Como `env` tiene el bit SUID de root, al lanzar `/bin/sh -p` desde él, el shell resultante conserva el privilegio efectivo de **root** en lugar de perderlo al arrancar.

![Escalada de privilegios a root](../images/WalkingCMS/walkingcms_escalada_privilegios_root.png)

*Figura 29. Tras ejecutar el comando, `whoami` confirma acceso como **root**, completando la escalada de privilegios sobre la máquina.*

---

## 14. Resultado

Se logró comprometer por completo la máquina objetivo siguiendo la siguiente cadena de ataque:

1. **Enumeración de directorios** con Gobuster → descubrimiento del subdirectorio `/wordpress/`.
2. **Identificación de tecnología** (Wappalyzer + código fuente) → WordPress 7.2.
3. **Enumeración automatizada** con WPScan → usuario `mario`, rutas sensibles expuestas (`xmlrpc.php`, `wp-cron.php`, `readme.html`).
4. **Confirmación manual** del usuario vía `?author=1` y mensaje de error de `wp-login.php`.
5. **Fuerza bruta de contraseña** con WPScan → credenciales `mario` / `love`.
6. **Ejecución remota de comandos** subiendo una shell inversa PHP a través del plugin File Manager.
7. **Escalada de privilegios a root** aprovechando el bit SUID sobre `/usr/bin/env`.

## 15. Conclusión

Esta práctica ilustra una cadena de ataque realista contra una instalación de WordPress: la exposición de información (versión del CMS, nombres de usuario, rutas administrativas) permite reducir drásticamente el esfuerzo de un ataque de fuerza bruta, y el acceso al panel de administración se traduce de forma casi directa en ejecución remota de comandos mediante la instalación de plugins con funcionalidades de edición de archivos. Finalmente, un binario con permisos **SUID** mal configurado (`env`) facilita el salto final a privilegios de **root**. Como medidas de mitigación se recomienda:

- Ocultar o eliminar la etiqueta `generator` y el archivo `readme.html` para no revelar la versión exacta del CMS.
- Deshabilitar XML-RPC y restringir el acceso a `wp-cron.php` si no son necesarios.
- Evitar la enumeración de usuarios por `?author=id`, bloqueando dicha ruta o redirigiéndola de forma genérica.
- Forzar contraseñas robustas y políticas de bloqueo de cuenta tras intentos fallidos (ej. plugins de límite de intentos de login).
- Restringir o eliminar la instalación de plugins capaces de editar archivos del sitio (como *file managers*) a usuarios no plenamente confiables.
- Revisar y eliminar permisos **SUID** innecesarios sobre binarios del sistema, contrastando contra referencias como GTFOBins.

---

*Reporte elaborado como parte de la práctica "WalkingCMS" (Fácil).*
