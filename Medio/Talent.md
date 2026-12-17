# Reporte de Práctica — Talent

**Plataforma:** TheHackersLabs (DockerLabs)
**Dificultad:** Medio
**Autor del laboratorio:** El Pingüino de Mario
**Categoría:** WordPress — Autenticación insegura y escalada de privilegios en Linux
**Herramientas utilizadas:** WPScan, exploit de secuestro de sesión (CVE-2025-34077), revshells.com (PHP PentestMonkey), Netcat, Python3

---

## 1. Objetivo

Para esta práctica se utiliza el laboratorio **Talent**, de dificultad **Media**. El objetivo es comprometer una instalación de WordPress a través de una vulnerabilidad de secuestro de sesión en el plugin **Pie Register**, obtener ejecución remota de comandos desde el panel de administración y escalar privilegios en el sistema a través de dos saltos de usuario sucesivos, hasta alcanzar acceso como **root**.

![Ficha del laboratorio Talent](../images/Talent/talent_ficha_laboratorio.png)

*Figura 1. Ficha de la práctica "Talent" en la plataforma, clasificada con dificultad **Medio** y publicada por El Pingüino de Mario.*

---

## 2. Despliegue del laboratorio

Se despliega la máquina vulnerable mediante el script de despliegue automático:

```bash
sudo bash auto_deploy.sh talent.tar
```

![Despliegue del contenedor Talent](../images/Talent/talent_despliegue_contenedor.png)

*Figura 2. Despliegue del contenedor Docker del laboratorio. Se obtiene la dirección IP asignada: **172.17.0.2**.*

> **Nota sobre el entorno:** más adelante, durante la fase de escalada de privilegios, se detectó que el contenedor no contaba con **Python** instalado, lo cual impedía avanzar con el vector de explotación correspondiente. Para solucionarlo (gracias al aporte de la comunidad, en especial a *first_atack*), se instaló manualmente desde el host:
>
> ```bash
> docker container ls                                        # obtener el ID del contenedor en ejecución
> sudo docker exec -it <ID_CONTENEDOR> sh -c "apt update -y"
> sudo docker exec -it <ID_CONTENEDOR> bash -c 'apt install python3 -y'
> ```

---

## 3. Reconocimiento inicial

Al visitar directamente la IP del objetivo se confirma que el puerto 80 expone una instalación de **WordPress**, sin necesidad de enumerar directorios adicionales:

```
http://172.17.0.2/
```

![Página inicial de WordPress](../images/Talent/talent_pagina_wordpress_inicial.png)

*Figura 3. Blog "Mi sitio WordPress" corriendo en la raíz del servidor. El menú superior ya anticipa funcionalidad de registro/login de usuarios (`Login`, `Profile`, `Registration`), típica de un plugin de gestión de miembros.*

Al conocer de antemano que el CMS en uso es WordPress, se procede directamente a la fase de escaneo, sin necesidad de identificar la tecnología por otros medios.

---

## 4. Escaneo con WPScan

```bash
wpscan --url http://172.17.0.2/ -e u,p
```

- **`--url http://172.17.0.2/`**: dirección del objetivo.
- **`-e u,p`**: enumera usuarios (`u`) y plugins (`p`) instalados.

![WPScan detecta el plugin pie-register desactualizado](../images/Talent/talent_wpscan_plugin_pie_register.png)

*Figura 4. WPScan identifica el plugin **pie-register**, con listado de directorio habilitado y, más importante, **desactualizado**: la versión instalada es anterior a la última disponible (**4.0.0.1**).*

Un plugin desactualizado es siempre un candidato prioritario para buscar vulnerabilidades conocidas (CVE) asociadas a su versión específica.

---

## 5. Investigación de la vulnerabilidad

Se investiga si existen vulnerabilidades públicas conocidas para el plugin **Pie Register** en versiones afectadas:

![Búsqueda del CVE de Pie Register](../images/Talent/talent_busqueda_cve_pie_register.png)

*Figura 5. La búsqueda confirma que la versión **3.7.1.0** (y anteriores) del plugin Pie Register es vulnerable a un **bypass de autenticación**, catalogado como **CVE-2025-34077**.*

Se localiza un exploit público para esta vulnerabilidad, desarrollado por **Mrj Haxcore**:

![Repositorio del exploit en GitHub](../images/Talent/talent_exploit_github_mrjhaxcore.png)

*Figura 6. Repositorio del exploit **CVE-2025-34077 — WordPress Pie Register ≤ 3.7.1.4 — Admin Privilege Escalation (Unauthenticated)**. Según su documentación, el plugin expone un endpoint sin autenticar que permite **secuestrar la sesión del administrador** (ID de usuario 1) enviando un payload específico, sin necesidad de credenciales.*

---

## 6. Explotación: secuestro de sesión del administrador

Se descarga el exploit (`pie.py`) y se ejecuta contra el objetivo:

```bash
python3 pie.py http://172.17.0.2/
```

![Estructura del exploit descargado](../images/Talent/talent_estructura_exploit_pie.png)

*Figura 7. Contenido del repositorio clonado: el script `pie.py` y su documentación (`README.md`).*

![Ejecución del exploit y obtención de cookies](../images/Talent/talent_ejecucion_exploit_cookies.png)

*Figura 8. El exploit envía el payload al endpoint vulnerable y reporta **"Successfully hijacked cookies for user_id=1 (admin)"**, entregando los valores de las cookies `wordpress_...` y `wordpress_logged_in_...` correspondientes a la sesión del administrador.*

---

## 7. Suplantación de la sesión de administrador

Con las cookies obtenidas, se abre el sitio en el navegador y, mediante las herramientas de desarrollador (pestaña **Storage/Almacenamiento → Cookies**), se **reemplaza el valor** de las cookies existentes por los entregados por el exploit:

![Edición de cookies desde las herramientas de desarrollador](../images/Talent/talent_cookies_navegador_storage.png)

*Figura 9. Cookies `wordpress_logged_in_...` y `wordpress_...` editadas manualmente con el valor (`Value`) proporcionado por el exploit, asociadas al dominio `172.17.0.2`.*

Al recargar la página, la sesión queda autenticada como **administrador**, sin haber utilizado ninguna credencial:

![Sesión de administrador confirmada](../images/Talent/talent_sesion_admin_confirmada.png)

*Figura 10. La barra superior del sitio ahora muestra la sesión activa como **admin**, confirmando el éxito del secuestro de sesión (*session hijacking*).*

---

## 8. Ejecución remota de comandos desde el panel

Con acceso total al panel de WordPress, se instala el plugin **File Manager** para poder editar archivos `.php` del sitio directamente desde el backend:

![Instalación del plugin File Manager](../images/Talent/talent_busqueda_plugin_file_manager.png)

*Figura 11. Búsqueda e instalación del plugin "File Manager" desde el repositorio oficial de plugins de WordPress.*

Se navega hasta la ruta `wp-content/index.php` y se reemplaza su contenido por el conocido payload de shell inversa en PHP, **PentestMonkey**:

![Localización del archivo index.php en wp-content](../images/Talent/talent_file_manager_index_php.png)

*Figura 12. Archivo `index.php` localizado en `html/wp-content/`, listo para ser editado con el payload de shell inversa.*

El payload se genera con la herramienta online [revshells.com](https://www.revshells.com/), configurando la IP y el puerto de la máquina atacante:

![Generador de reverse shell](../images/Talent/talent_generador_reverse_shell.png)

*Figura 13. Generación del payload "PHP PentestMonkey" apuntando a la IP del atacante (`192.168.0.101`) en el puerto `7777`, junto con el comando del listener (`nc -lvnp 7777`).*

Antes de ejecutar el payload, se deja Kali a la escucha:

```bash
nc -lvnp 7777
```

![Listener de Netcat en espera](../images/Talent/talent_listener_netcat.png)

*Figura 14. Netcat a la escucha en el puerto 7777, listo para recibir la conexión del payload.*

Al visitar `http://172.17.0.2/wp-content/index.php` desde el navegador, el payload se ejecuta y se recibe la conexión entrante:

![Shell obtenida como www-data](../images/Talent/talent_shell_www_data_obtenida.png)

*Figura 15. El listener recibe la conexión desde 172.17.0.2, obteniendo una shell como el usuario del servicio web **www-data**, dentro del contenedor `0edac8051be4`.*

---

## 9. Escalada de privilegios — Primer salto: www-data → bobby

Ya dentro del sistema, se revisan los permisos de `sudo` asociados al usuario actual:

```bash
sudo -l
```

![Permisos sudo del usuario www-data](../images/Talent/talent_sudo_l_www_data_bobby.png)

*Figura 16. La salida de `sudo -l` revela que `www-data` puede ejecutar `/usr/bin/python3` como el usuario **bobby**, sin contraseña (`NOPASSWD`).*

Se aprovecha este permiso para obtener una shell interactiva como `bobby`, invocando Python para lanzar `/bin/bash`:

```bash
sudo -u bobby /usr/bin/python3 -c 'import os; os.system("/bin/bash")'
```

**Desglose del comando:**

- **`sudo -u bobby`**: ejecuta el binario indicado asumiendo la identidad del usuario destino **bobby**, sin solicitar contraseña gracias a la regla `NOPASSWD` configurada para `www-data`.
- **`/usr/bin/python3`**: invoca el intérprete de Python exacto permitido por la regla de `sudoers`.
- **`-c '...'`**: indica a Python que ejecute directamente la línea de código pasada como argumento.
- **`import os; os.system("/bin/bash")`**: importa el módulo `os` y llama a `os.system()` para lanzar `/bin/bash`, heredando el UID/GID efectivo de `bobby`.

![Shell obtenida como el usuario bobby](../images/Talent/talent_escalada_usuario_bobby.png)

*Figura 17. Tras ejecutar el comando, `whoami` confirma el cambio de contexto al usuario **bobby**.*

---

## 10. Escalada de privilegios — Segundo salto: bobby → root

Se repite la verificación de permisos, esta vez como `bobby`:

```bash
sudo -l
```

![Permisos sudo del usuario bobby](../images/Talent/talent_sudo_l_bobby_backup_py.png)

*Figura 18. El usuario `bobby` puede ejecutar, sin contraseña y como **cualquier usuario (ALL)**, el script `/usr/bin/python3 /opt/backup.py`.*

A simple vista, esta regla parece inofensiva: solo permite ejecutar un script de backup específico, no un intérprete libre. Sin embargo, es vulnerable a una técnica conocida como **Python Library Hijacking** (secuestro de módulo), combinada con el hecho de que el script se ejecuta con privilegios de **root** vía `sudo`.

**¿Por qué funciona este ataque?**

- **El script legítimo importa `shutil`:** dentro de `/opt/backup.py` (un script que, a juzgar por su nombre, realiza copias de seguridad) existe una línea como `import shutil` o `from shutil import ...`.
- **El directorio de trabajo actual (`.`) se antepone en `sys.path`:** al ejecutar `python3 /opt/backup.py` estando posicionados en `/opt`, Python agrega el directorio actual (`/opt`) **antes** que las rutas estándar del sistema (como `/usr/lib/python3.x`) en su lista de búsqueda de módulos.
- **Se crea un `shutil.py` falso en `/opt`:** al escribir `import os; os.system("/bin/bash")` en `/opt/shutil.py`, se intercepta la importación. En lugar de cargar el módulo `shutil` real de la biblioteca estándar, el intérprete ejecuta el archivo malicioso en cuanto `backup.py` intenta importarlo.
- **Herencia de privilegios de root vía `sudo`:** como el proceso se lanza con `sudo /usr/bin/python3 /opt/backup.py`, tanto `backup.py` como el `shutil.py` malicioso se ejecutan con **UID 0 (root)**, por lo que `os.system("/bin/bash")` abre una shell con privilegios de root.

Se ejecutan los siguientes comandos:

```bash
cd /opt
echo 'import os; os.system("/bin/bash")' > /opt/shutil.py
sudo /usr/bin/python3 /opt/backup.py
```

**Qué hace cada paso:**

1. **`cd /opt`**: se posiciona en el directorio donde está `backup.py` y donde se colocará el módulo falso; de no estar en `/opt` como directorio de trabajo, este no entraría automáticamente al inicio de `sys.path`.
2. **`echo '...' > /opt/shutil.py`**: crea (o sobrescribe) `/opt/shutil.py` con el código que lanza `/bin/bash`.
3. **`sudo /usr/bin/python3 /opt/backup.py`**: ejecuta `backup.py` como root; al realizar `import shutil`, Python carga el `/opt/shutil.py` malicioso en lugar del módulo real, entregando una shell con privilegios de **root**.

![Creación del módulo shutil.py malicioso](../images/Talent/talent_creacion_shutil_malicioso.png)

*Figura 19. Creación del archivo `/opt/shutil.py` con el payload, y ejecución de `backup.py` a través de `sudo`.*

![Escalada de privilegios a root](../images/Talent/talent_escalada_privilegios_root.png)

*Figura 20. Tras la ejecución, `whoami` confirma acceso como **root**, completando la cadena de escalada de privilegios sobre la máquina.*

---

## 11. Resultado

Se logró comprometer por completo la máquina objetivo siguiendo la siguiente cadena de ataque:

1. **Identificación** de una instalación de WordPress expuesta en el puerto 80.
2. **Enumeración** con WPScan → plugin **Pie Register** desactualizado.
3. **Explotación de CVE-2025-34077** → secuestro de la sesión del administrador (sin autenticación).
4. **Suplantación de sesión** mediante la edición manual de cookies en el navegador.
5. **Ejecución remota de comandos** instalando el plugin File Manager y subiendo una shell inversa PHP.
6. **Primer salto de privilegios**: `www-data` → `bobby`, vía permiso `sudo` sobre `/usr/bin/python3`.
7. **Segundo salto de privilegios**: `bobby` → `root`, vía *Python Library Hijacking* sobre `/opt/backup.py`.

## 12. Conclusión

Esta práctica combina dos categorías de riesgo frecuentes en entornos reales: por un lado, un **plugin de WordPress desactualizado** con una vulnerabilidad crítica de bypass de autenticación que permite secuestrar la sesión del administrador sin credenciales; por otro, una cadena de **configuraciones de `sudo` demasiado permisivas** que, combinadas con la forma en que Python resuelve sus importaciones, derivan en una escalada completa a root. Como medidas de mitigación se recomienda:

- Mantener todos los plugins de WordPress actualizados a su última versión y eliminar aquellos que no estén en uso.
- Monitorear avisos de seguridad (CVE) asociados a los plugins instalados, especialmente los de gestión de usuarios/membresías.
- Restringir o eliminar la instalación de plugins capaces de editar archivos del sitio (como *file managers*) a usuarios no plenamente confiables.
- Evitar reglas de `sudo` que permitan ejecutar intérpretes de propósito general (Python, Perl, Node, etc.) como otros usuarios, incluso apuntando a un script específico, salvo que dicho script esté completamente auditado.
- Ejecutar scripts privilegiados especificando rutas absolutas para todos sus módulos o fijando `PYTHONPATH`/`sys.path` de forma explícita, evitando que el directorio de trabajo actual sea consultado antes que las rutas del sistema.

---

*Reporte elaborado como parte de la práctica "Talent" (Medio).*
