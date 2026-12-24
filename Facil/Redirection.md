# Reporte de Práctica — Redirection

**Plataforma:** TheHackersLabs (DockerLabs)
**Dificultad:** Fácil
**Autor del laboratorio:** El Pingüino de Mario
**Categoría:** Open Redirect (varios niveles de bypass) + Escalada de privilegios vía `sudo cp`
**Herramientas utilizadas:** Nmap, Burp Suite, SSH, Nano

---

## 1. Objetivo

Para esta práctica se utiliza el laboratorio **Redirection**, compuesto por **tres sub-laboratorios** independientes, cada uno con un nivel creciente de protección contra la vulnerabilidad **Open Redirect**. El objetivo es completar los tres retos de bypass y, posteriormente, acceder vía SSH para realizar una escalada de privilegios hasta obtener acceso como **root**.

![Ficha del laboratorio Redirection](../images/Redirection/redirection_ficha_laboratorio.png)

*Figura 1. Ficha de la práctica "Redirection" en la plataforma, clasificada con dificultad **Fácil** y publicada por El Pingüino de Mario.*

![Aprendizaje previsto del laboratorio](../images/Redirection/redirection_aprendizaje_previsto.png)

*Figura 2. Descripción oficial: **"Máquina donde se incluyen distintos laboratorios vulnerables a la vulnerabilidad Open Redirect. No hay escalada de privilegios en esta máquina."** Aunque esta es la descripción original del laboratorio, durante la resolución de la práctica se identificó y documentó, adicionalmente, una vía de escalada de privilegios disponible en el sistema (ver sección 7), por lo que se incluye en este reporte para dejar constancia completa del proceso realizado.*

### ¿Qué es un Open Redirect?

Un **Open Redirect** (redirección abierta) es una vulnerabilidad web en la que una aplicación acepta una URL controlada por el usuario (normalmente en un parámetro de consulta o cabecera) y redirige el navegador hacia ella **sin validar adecuadamente su destino**. Como la redirección parte de un dominio legítimo, el usuario tiende a confiar en el enlace, aunque termine aterrizando en un sitio externo controlado por un atacante (por ejemplo, en campañas de *phishing*):

```
https://banco-ejemplo.com/login?next=https://sitio-falso.example/phish
```

---

## 2. Despliegue del laboratorio

Se despliega la máquina vulnerable mediante el script de despliegue automático:

```bash
sudo bash auto_deploy.sh redirection.tar
```

![Despliegue del contenedor Redirection](../images/Redirection/redirection_despliegue_contenedor.png)

*Figura 3. Despliegue del contenedor Docker del laboratorio. Se obtiene la dirección IP asignada: **172.17.0.2**.*

---

## 3. Reconocimiento (Escaneo de puertos y servicios)

Se realiza un escaneo completo de puertos con Nmap, para identificar los protocolos y servicios disponibles:

```bash
sudo nmap -p- -sS -sC -sV --min-rate 5000 -n -Pn -vvv 172.17.0.2
```

![Inicio del escaneo Nmap](../images/Redirection/redirection_inicio_escaneo_nmap.png)

*Figura 4. Lanzamiento del escaneo agresivo contra **172.17.0.2**.*

![Resultado del escaneo Nmap](../images/Redirection/redirection_resultado_escaneo_nmap.png)

*Figura 5. Se identifican dos puertos abiertos: **22/tcp (SSH, OpenSSH 9.2p1 Debian)** y **80/tcp (HTTP, Apache httpd 2.4.62 Debian)**, con el título **"Laboratorio de Open Redirect"**.*

---

## 4. Reconocimiento de la aplicación web

Al visitar `http://172.17.0.2/` se encuentra la página principal, que presenta **tres sub-laboratorios** independientes y un botón final para validar la práctica una vez completados:

![Página principal con los tres laboratorios](../images/Redirection/redirection_pagina_principal_tres_laboratorios.png)

*Figura 6. "Bienvenido al Laboratorio de Open Redirect": la página indica que se podrá practicar la vulnerabilidad **"tanto a nivel básico como realizando algún tipo de bypass de la restricción"**, con rutas `/laboratorio1`, `/laboratorio2` y `/laboratorio3`.*

---

## 5. Laboratorio 1 — Open Redirect sin restricciones

Al acceder a `/laboratorio1/`, se presenta un botón que redirige a otro sitio:

![Página inicial del laboratorio 1](../images/Redirection/redirection_laboratorio1_pagina_inicial.png)

*Figura 7. "Haz clic en el siguiente enlace para ser redirigido" — botón **"Ir a otro sitio"**.*

Este primer nivel no implementa ninguna validación sobre el parámetro `url`, por lo que basta con modificar directamente la URL en el navegador para controlar el destino de la redirección:

```
http://172.17.0.2/laboratorio1/redirect.php?url=http://netacad.com/es/
```

![Enlace de destino por defecto en laboratorio 1](../images/Redirection/redirection_laboratorio1_url_destino_google.png)

*Figura 8. El destino original del botón apunta a `url=http://google.com`; al no existir validación, el parámetro puede sustituirse libremente (en este caso, se usó la página de Cisco/NetAcad como ejemplo).*

Como vía alternativa de descubrimiento, también es posible identificar esta vulnerabilidad interceptando el tráfico con **Burp Suite** y analizando la petición HTTP generada al pulsar el botón:

![Petición interceptada con Burp Suite](../images/Redirection/redirection_laboratorio1_burpsuite_peticion.png)

*Figura 9. Petición `GET /laboratorio1/redirect.php?url=http://google.com` capturada en el proxy de Burp Suite, mostrando claramente el parámetro vulnerable.*

---

## 6. Laboratorio 2 — Bypass mediante el carácter `@`

Este segundo nivel presenta una validación básica: solo permite redirigir hacia `google.com`.

![Página inicial del laboratorio 2](../images/Redirection/redirection_laboratorio2_pagina_inicial.png)

*Figura 10. "Haz clic en el siguiente enlace para ir a Google" — botón **"Ir a Google"**.*

![Enlace de destino por defecto en laboratorio 2](../images/Redirection/redirection_laboratorio2_url_destino_google.png)

*Figura 11. El botón apunta, por defecto, a `url=https://www.google.com`.*

Al intentar repetir el mismo procedimiento que en el laboratorio 1 (sustituir directamente el dominio completo):

```
http://172.17.0.2/laboratorio2/redirect.php?url=https://www.netacad.com/
```

![Redirección no permitida en laboratorio 2](../images/Redirection/redirection_laboratorio2_redireccion_no_permitida.png)

*Figura 12. El servidor responde: **"Redirección no permitida. Solo puedes redirigirte a Google"**, evidenciando un filtro que valida el destino.*

### 6.1 El truco del `@`

Para evadir esta restricción se aprovecha el carácter **`@`** dentro de la URL:

```
http://172.17.0.2/laboratorio2/redirect.php?url=https://www.google.com@netacad.com/
```

El truco del `@` en una URL de Open Redirect funciona porque **el navegador y el filtro del servidor interpretan la URL de forma distinta**, según el estándar **RFC 3986** de direcciones web.

**Desglose de la URL:**

- **Endpoint vulnerable:** `http://172.17.0.2/laboratorio2/redirect.php` (recibe el parámetro `url`).
- **`userinfo` (engañoso):** `https://www.google.com` (la parte antes de `@`).
- **`@`**: separador de autoridad según RFC 3986.
- **Host real de destino:** `netacad.com/` (lo que va después de `@`).

**¿Por qué «engaña» a `redirect.php`?**

Muchas implementaciones de protección contra Open Redirect revisan el parámetro `url` con un filtro flojo (por ejemplo, *"¿contiene `google.com`?"* o *"¿empieza con `https://www.google.com`?"*). Como `google.com` aparece escrito ahí, el script responde «vale» y autoriza la redirección hacia esa misma cadena.

**¿Qué hace realmente el navegador?**

En el estándar de las URL, el `@` divide la zona de acceso en dos partes:

- **Antes del `@`** (`https://www.google.com`): el navegador lo trata como si fuera un **nombre de usuario** (un dato decorativo/credencial, no el servidor).
- **Después del `@`** (`netacad.com/`): ese es el **servidor real** al que el navegador abre la conexión.

Por ello, aunque se escribe `google.com` como cebo, el navegador termina conectando con **`netacad.com`**, no con Google.

---

## 7. Laboratorio 3 — Validación por sub-dominio de Google

El tercer nivel es el más robusto: no solo rechaza dominios distintos a Google, sino también el truco del `@` (tanto en texto plano como codificado `%40`).

![Página inicial del laboratorio 3](../images/Redirection/redirection_laboratorio3_pagina_inicial.png)

*Figura 13. "Haz clic en el siguiente enlace para ir a Google" — botón **"Ir a Google"**.*

![Enlace de destino por defecto en laboratorio 3](../images/Redirection/redirection_laboratorio3_url_destino_google.png)

*Figura 14. El botón apunta, por defecto, a `url=https://www.google.com`.*

![Petición interceptada con Burp Suite en laboratorio 3](../images/Redirection/redirection_laboratorio3_burpsuite_peticion.png)

*Figura 15. Captura de la petición `GET /laboratorio3/redirect.php?url=https://www.google.com` con Burp Suite.*

Al intentar los mismos vectores usados en los laboratorios anteriores:

```
http://172.17.0.2/laboratorio3/redirect.php?url=https://netacad.com/
http://172.17.0.2/laboratorio3/redirect.php?url=https://www.google.com@netacad.com
```

![Redirección no permitida en laboratorio 3](../images/Redirection/redirection_laboratorio3_redireccion_no_permitida.png)

*Figura 16. Ambos intentos son rechazados con el mismo mensaje: **"Redirección no permitida. Solo puedes redirigirte a Google."***

### 7.1 Bypass mediante sub-dominio legítimo

Dado que el filtro de este nivel sí requiere que el **host** comience o termine en `google.com`, la estrategia consiste en modificar únicamente el **subdominio**, manteniendo siempre `google.com` como parte real y válida del host:

```
http://172.17.0.2/laboratorio3/redirect.php?url=https://gemini.google.com
```

![Bypass exitoso redirigiendo a Gemini](../images/Redirection/redirection_laboratorio3_bypass_gemini_exitoso.png)

*Figura 17. La redirección es aceptada y el navegador termina en **`gemini.google.com/app`**, un subdominio legítimo de Google distinto al usado por defecto.*

### 7.2 Riesgo conceptual: dominios que *simulan* pertenecer a Google

Aunque en este laboratorio cambiar el subdominio hacia otro servicio de Google puede parecer un hallazgo de bajo impacto, el riesgo real de este tipo de validación aparece cuando el filtro es débil y acepta dominios controlados por terceros que **simulan** pertenecer a Google — por ejemplo, mediante *typosquatting* o *IDN homograph attacks*, fuera del control del filtro.

A modo ilustrativo, se construye una URL que simula este escenario, usando un dominio de ejemplo no registrado (`atacante.example`):

```
http://172.17.0.2/laboratorio3/redirect.php?url=https://www.google.com.atacante.example
```

![URL de ejemplo con dominio ficticio que simula pertenecer a Google](../images/Redirection/redirection_ejemplo_url_bypass_arroba.png)

*Figura 18. Ejemplo conceptual de una URL en la que `www.google.com` aparece como **subdominio** de un dominio externo (`atacante.example`), que es el host real al que se conectaría el navegador si dicho dominio existiera.*

![Resultado del intento de conexión al dominio ficticio](../images/Redirection/redirection_ejemplo_error_conexion_atacante.png)

*Figura 19. Como `atacante.example` no es un dominio real, la conexión falla con un error SSL (**"Secure Connection Failed"**); sin embargo, esto ilustra que **si** ese dominio existiera y fuera controlado por un atacante, el navegador terminaría conectándose ahí, interpretando `www.google.com` solo como un subdominio dentro de ese dominio externo, no como el destino real.*

**Mitigación recomendada:** en lugar de validar el destino con comparaciones de texto (`strpos`, expresiones regulares mal ancladas, "¿contiene/empieza con `google.com`?"), se debe **parsear la URL** y validar el **host exacto** contra una lista blanca explícita de dominios permitidos, además de restringir el esquema a `https`.

---

## 8. Finalización de los laboratorios y obtención de credenciales

Tras completar los tres niveles, se pulsa el botón **"Clic Aquí Cuando hayas Completado los Laboratorios"**:

![Botones de los tres laboratorios y botón de finalización](../images/Redirection/redirection_botones_laboratorios_completados.png)

*Figura 20. Panel con los accesos a los tres laboratorios y el botón de verificación final.*

![Credenciales SSH reveladas](../images/Redirection/redirection_credenciales_ssh_reveladas.png)

*Figura 21. El sistema confirma la resolución de los retos y entrega credenciales de acceso SSH: usuario **`balu`**, contraseña **`balulero`**.*

---

## 9. Acceso inicial por SSH

Con las credenciales obtenidas, se inicia sesión directamente por SSH, en el mismo puerto 22 identificado durante el reconocimiento:

```bash
ssh balu@172.17.0.2
```

![Comando de conexión SSH](../images/Redirection/redirection_comando_ssh_balu.png)

*Figura 22. Comando de conexión SSH como el usuario `balu`.*

![Conexión SSH establecida](../images/Redirection/redirection_conexion_ssh_exitosa.png)

*Figura 23. Tras aceptar la huella del host y autenticar con `balulero`, se obtiene acceso a una Kali Linux 7.1.5 (contenedor `78fc7bfef9d7`).*

---

## 10. Escalada de privilegios

Una vez iniciada la sesión, se revisan los permisos disponibles. Lo primero es moverse al directorio raíz y listar su contenido:

```bash
cd / && ls -la
```

**Desglose del comando `ls -la`:**

| Parte | Función |
|---|---|
| `ls` | Lista el contenido de un directorio. |
| `-l` | Formato largo: muestra permisos, dueño, grupo, tamaño y fecha. |
| `-a` | *All*: incluye archivos y carpetas ocultos (`.bashrc`, `.ssh`, `.` y `..`). |

![Listado del directorio raíz](../images/Redirection/redirection_listado_raiz_secret_bak.png)

*Figura 24. Entre los archivos de la raíz del sistema destaca **`secret.bak`**, propiedad del usuario `balu`.*

### 10.1 Lectura de credenciales adicionales

```bash
cat secret.bak
```

![Contenido del archivo secret.bak](../images/Redirection/redirection_contenido_secret_bak.png)

*Figura 25. El archivo contiene las credenciales de un segundo usuario del sistema: **`balulito:balulerochingon`**.*

### 10.2 Movimiento lateral y revisión de permisos sudo

Con estas credenciales se cambia al usuario `balulito`:

```bash
su balulito      # contraseña: balulerochingon
sudo -l
```

**Desglose de `sudo -l`:**

| Parte | Función |
|---|---|
| `sudo` | Ejecuta comandos con privilegios delegados (por defecto, los de root). |
| `-l` | *List*: muestra las reglas de `sudo` asignadas al usuario actual (si requiere contraseña, si hay `NOPASSWD`, qué binarios o argumentos están permitidos o bloqueados). |

![Permisos sudo del usuario balulito](../images/Redirection/redirection_sudo_l_balulito.png)

*Figura 26. El usuario `balulito` tiene permiso para ejecutar **`/bin/cp` como cualquier usuario (incluyendo root), sin contraseña**, mediante la regla `(ALL) NOPASSWD: /bin/cp`.*

Aunque `cp` **no** ejecuta comandos por sí mismo como lo haría un intérprete, el hecho de poder **copiar archivos con privilegios de root** representa un riesgo serio en auditoría, ya que puede permitir:

- **Sobrescribir archivos sensibles del sistema** (configuraciones, scripts ejecutados por root, claves SSH autorizadas, etc.).
- **Clonar o extraer archivos** que normalmente no se podrían leer.
- **Preparar una escalada indirecta**, copiando un contenido controlado sobre un archivo que luego otro proceso o usuario ejecuta.

### 10.3 Identificación del archivo objetivo: `/etc/passwd`

Se revisa el contenido del archivo de cuentas del sistema:

```bash
cat /etc/passwd
```

![Contenido de /etc/passwd](../images/Redirection/redirection_contenido_etc_passwd.png)

*Figura 27. Entre las entradas destaca la primera línea: **`root:x:0:0:root:/root:/bin/bash`**.*

**Desglose campo por campo de la entrada de `root`:**

| Campo | Valor | Significado |
|---|---|---|
| 1. Usuario | `root` | Nombre de la cuenta administrativa principal. |
| 2. Contraseña | `x` | Marcador de que el hash no está aquí sino en `/etc/shadow` (protegido). |
| 3. UID | `0` | Identificador de superusuario; en Linux, UID 0 equivale a privilegios máximos. |
| 4. GID | `0` | Grupo principal asociado (root). |
| 5. Comentario | `root` | Etiqueta descriptiva de la cuenta. |
| 6. Directorio home | `/root` | Carpeta personal del administrador. |
| 7. Shell | `/bin/bash` | Intérprete interactivo asignado al iniciar sesión. |

### 10.4 Manipulación de /etc/passwd mediante el permiso sobre `cp`

Conociendo que es posible copiar archivos con permisos de administrador, se crea una copia editable del archivo de cuentas:

```bash
cp /etc/passwd /tmp/passwd
nano /tmp/passwd
```

**Desglose de `cp /etc/passwd /tmp/passwd`:**

| Parte | Función |
|---|---|
| `cp` | Comando de copia (*copy*); duplica un archivo o directorio. |
| `/etc/passwd` | Ruta **origen**: el archivo original de cuentas de usuario del sistema. |
| `/tmp/passwd` | Ruta **destino**: crea (o sobrescribe) una copia en `/tmp`, un directorio temporal de uso común en pruebas. |

Dentro del editor, se modifica la entrada original de `root`, **eliminando la `x`** del segundo campo:

```
# Antes:
root:x:0:0:root:/root:/bin/bash

# Después:
root::0:0:root:/root:/bin/bash
```

![Edición del archivo /tmp/passwd con Nano](../images/Redirection/redirection_edicion_nano_etc_passwd.png)

*Figura 28. Edición en curso dentro de Nano: se elimina la `x` justo después de `root:`.*

Al eliminar la `x` del segundo campo, la cuenta **no «pierde» su contraseña** en el sentido de bloqueo: se elimina la referencia al hash en `/etc/shadow` y el campo queda vacío. En sistemas donde la pila de autenticación lo permita, esto puede habilitar el **acceso sin contraseña** para dicha cuenta — una falla grave de control de acceso.

### 10.5 Sobrescritura del archivo real mediante sudo

Con la copia ya modificada, se sobrescribe el archivo real del sistema aprovechando el permiso `NOPASSWD` sobre `/bin/cp`:

```bash
sudo -u root /bin/cp /tmp/passwd /etc/passwd
```

**Desglose del comando:**

| Parte | Función |
|---|---|
| `sudo` | Ejecuta el comando con privilegios delegados. |
| `-u root` | Especifica explícitamente el usuario destino (root). |
| `/bin/cp` | Binario de copia exacto permitido en la regla `NOPASSWD`. |
| `/tmp/passwd` | Archivo **origen** (la copia editada). |
| `/etc/passwd` | Archivo **destino** (el registro real de cuentas del sistema). |

Finalmente, al haber «quitado la contraseña» de la cuenta root, basta con cambiar de usuario para que el sistema permita el acceso sin solicitar credencial:

```bash
su root
```

![Escalada de privilegios a root](../images/Redirection/redirection_escalada_privilegios_root.png)

*Figura 29. Tras sobrescribir `/etc/passwd` y cambiar a `root`, `whoami` confirma acceso total al sistema como **root**, completando la escalada de privilegios.*

---

## 11. Resultado

Se logró completar la máquina objetivo siguiendo la siguiente cadena:

1. **Laboratorio 1**: Open Redirect directo, sin ninguna validación sobre el parámetro `url`.
2. **Laboratorio 2**: bypass de un filtro de texto mediante el truco del carácter **`@`** (confusión entre `userinfo` y `host` según RFC 3986).
3. **Laboratorio 3**: bypass de una validación por sufijo/prefijo de dominio, usando un **subdominio legítimo de Google** (`gemini.google.com`).
4. **Obtención de credenciales SSH** (`balu` / `balulero`) tras completar los tres retos.
5. **Escalada de privilegios**: lectura de `secret.bak` → credenciales de `balulito` → abuso de permiso `sudo NOPASSWD` sobre `/bin/cp` → sobrescritura de `/etc/passwd` eliminando el hash de la contraseña de root → acceso directo como **root**.

## 12. Conclusión

Esta práctica demuestra que una misma vulnerabilidad —**Open Redirect**— puede mitigarse con distintos niveles de rigor, y que las validaciones basadas en coincidencias de texto (contiene/empieza con cierto dominio) son insuficientes y fácilmente evadibles mediante técnicas conocidas, como el uso del carácter `@` o el abuso de subdominios legítimos. Asimismo, la fase de escalada de privilegios refuerza un patrón ya visto en prácticas anteriores: otorgar `sudo` sobre binarios aparentemente inofensivos (en este caso `cp`) puede ser suficiente para comprometer archivos críticos del sistema, como `/etc/passwd`. Como medidas de mitigación se recomienda:

- Validar redirecciones **parseando la URL** y comparando el **host exacto** contra una lista blanca de dominios permitidos, nunca mediante `strpos`/regex sobre la cadena completa.
- Restringir el esquema de las URLs de redirección a `https` y rechazar cualquier componente `userinfo` (presencia de `@` antes del host).
- Preferir, cuando sea posible, redirecciones basadas en identificadores internos (p. ej., `?next=2` mapeado a una lista fija de rutas) en lugar de URLs completas controladas por el usuario.
- Evitar almacenar credenciales en archivos de respaldo (`.bak`) accesibles por otros usuarios del sistema.
- Restringir los permisos de `sudo` al mínimo indispensable, considerando que incluso binarios de uso común como `cp` pueden utilizarse para sobrescribir archivos críticos del sistema si se permite su ejecución sobre rutas arbitrarias.

---

*Reporte elaborado como parte de la práctica "Redirection" (Fácil).*
