# Reporte de Práctica — Adopting

**Plataforma:** DockerLabs
**Dificultad:** Medio
**Autor del laboratorio:** Gorka
**Categoría:** Web Cache Deception / Shared Cache Poisoning y exposición de `/etc/passwd`
**Herramientas utilizadas:** Nmap, Burp Suite (Repeater, Match & Replace), SSH

---

## 1. Objetivo

Para esta práctica se utiliza el laboratorio **Adopting**, una plataforma ficticia de apadrinamiento de pingüinos. El reto gira alrededor de una vulnerabilidad de **caché web compartida (shared/reverse-proxy cache)** mal configurada, que permite filtrar un documento interno restringido a un usuario sin privilegios de administrador. Tras obtener credenciales de ese documento y acceder por **SSH**, el laboratorio plantea además un escenario de **escalada de privilegios a través de un `/etc/passwd` escribible**, cuyo resultado final —y la razón técnica exacta de por qué no culminó con éxito— se documenta en detalle en la última sección de este reporte.

![Ficha del laboratorio Adopting](../images/Adopting/01-tarjeta-maquina-adopting.png)

*Figura 1. Ficha de la práctica "Adopting" en la plataforma, clasificada con dificultad **Medio** y publicada por Gorka.*

---

## 2. Despliegue del laboratorio

Se despliega la máquina vulnerable mediante el script de despliegue automático:

```bash
sudo bash auto_deploy.sh adopting.tar
```

![Despliegue del contenedor Adopting](../images/Adopting/02-despliegue-maquina-dockerlabs.png)

*Figura 2. Despliegue del contenedor Docker del laboratorio Adopting. La herramienta asigna la dirección **172.17.0.2** como IP de la máquina objetivo.*

---

## 3. Reconocimiento (Escaneo de puertos y servicios)

Se realiza un escaneo completo de puertos con Nmap:

```bash
sudo nmap -p- -sS -sC -sV -T5 -n -vvv -Pn 172.17.0.2
```

Este comando ejecuta un escaneo exhaustivo y agresivo contra el host `172.17.0.2` (una IP típica de la red *bridge* predeterminada de Docker): revisa los 65,535 puertos TCP mediante sondeo SYN, identifica versiones y ejecuta scripts por defecto, omitiendo el descubrimiento previo de host y la resolución DNS.

**Desglose flag por flag**

| Elemento | Función | Impacto práctico |
|---|---|---|
| `sudo` | Eleva privilegios a root. | Necesario para construir paquetes *raw* TCP (`-sS`) y evitar el *fallback* a `-sT`. |
| `nmap` | Motor de escaneo de red. | Coordina descubrimiento, sondeo de puertos, detección de versiones y NSE. |
| `-p-` | Escanea todos los puertos TCP (1-65535). | Evita el sesgo del top 1,000; aumenta el tiempo y el ruido en red. |
| `-sS` | *TCP SYN scan* (*stealth* / semiabierto). | Envía SYN; si recibe SYN-ACK, responde RST sin completar el *handshake*. |
| `-sC` | Ejecuta el conjunto de scripts NSE por defecto. | Recaba banners extra, certificados TLS, títulos HTTP y comprobaciones básicas. |
| `-sV` | Sondea puertos abiertos para detectar servicio y versión. | Envía *probes* específicos; puede tardar más en puertos filtrados o no estándar. |
| `-T5` | Plantilla de temporización más agresiva (*insane*). | Reduce *timeouts* y reintentos; acelera el cierre, pero arriesga falsos negativos. |
| `-n` | Desactiva la resolución DNS inversa (PTR). | Elimina esperas de DNS y evita consultas externas innecesarias. |
| `-vvv` | Verbose máximo. | Muestra puertos abiertos al instante, fases internas y errores de *probes*. |
| `-Pn` | Omite el descubrimiento de host (*no ping*). | Trata `172.17.0.2` como activo aunque bloquee ICMP ECHO o *probes* ARP. |
| `172.17.0.2` | Objetivo IPv4. | Suele corresponder al primer contenedor en la red *bridge* de Docker. |

![Inicio del escaneo Nmap](../images/Adopting/03-escaneo-nmap-inicio.png)

*Figura 3. Lanzamiento del escaneo contra **172.17.0.2**, con el descubrimiento de host desactivado (`-Pn`).*

![Resultado del escaneo Nmap](../images/Adopting/04-resultado-nmap-puertos.png)

*Figura 4. Resultado del escaneo: el puerto **22/tcp** expone **OpenSSH 10.2** y el puerto **2300/tcp** (identificado por la tabla de servicios de IANA como `cvmmon`, una mera coincidencia de nomenclatura y no evidencia de ese software) expone una aplicación web cuyo *fingerprint* HTTP ya revela cabeceras muy relevantes: **`X-Cache: BYPASS`** y **`Cache-Control: public, max-age=0`**, indicio temprano de que existe una capa de caché intermedia frente a la aplicación.*

---

## 4. Reconocimiento de la aplicación web

Al visitar `http://172.17.0.2:2300/` se presenta **"Adopta un Pingüino"**, una plataforma de apadrinamiento simbólico con programas de pago (individuales y corporativos).

![Página principal de Adopta un Pingüino](../images/Adopting/05-pagina-adopta-pinguino.png)

*Figura 5. Portada de la aplicación, con programas de apadrinamiento y estadísticas del "santuario".*

Para analizar el tráfico con Burp Suite, se crea una cuenta de prueba:

![Formulario de registro de cuenta](../images/Adopting/06-formulario-registro-cuenta.png)

*Figura 6. Registro de la cuenta `salva@gmail.com`, con contraseña `salva123`.*

---

## 5. Fundamentos de la vulnerabilidad: Web Cache Deception

Muchas aplicaciones modernas colocan una **caché compartida** (un CDN, un *reverse proxy* como Varnish/Nginx, o una caché de *gateway*) delante del servidor de aplicación, con el fin de servir respuestas repetidas sin golpear el backend cada vez. El problema de seguridad surge cuando esa caché decide **qué guardar y a quién entregárselo** usando criterios demasiado simples —normalmente, solo la **ruta (path)** de la URL— sin tener en cuenta que el contenido de esa respuesta **depende de quién la pidió** (por ejemplo, mediante una cookie de sesión o un token de autorización).

Esto da lugar a dos problemas relacionados, ambos presentes en este laboratorio:

- **Exposición de contenido privado a otros usuarios (Web Cache Deception / Poisoning):** si la caché guarda la respuesta de un recurso privado (como la factura de un usuario) bajo una clave que no incluye su identidad, **cualquier otra persona que solicite exactamente la misma ruta** recibirá esa respuesta cacheada, sin que el backend vuelva a verificar si tiene permiso para verla.
- **Bypass de controles de autorización:** si el backend legítimamente rechaza una petición (por ejemplo, con un error 403 "admin required"), pero esa misma ruta fue cacheada previamente a partir de una respuesta **autorizada** (la de un usuario con privilegios), la caché puede servir esa respuesta autorizada a **cualquiera**, sin pasar de nuevo por la verificación del backend.

La pista más clara de esta vulnerabilidad en el reconocimiento inicial es la cabecera **`X-Cache`** (con valores como `MISS`, `HIT` o `BYPASS`) y **`X-Cache-Key`**, que revela exactamente qué usa la caché como identificador de la entrada guardada.

---

## 6. Explotación — Fase 1: Generar un documento propio para analizar

Para entender cómo se comporta la caché con un recurso real, se completa el flujo normal de apadrinamiento: selección de un programa, confirmación de datos y generación de un certificado en PDF.

![Selección del programa "Apadrina una Colonia"](../images/Adopting/07-pagina-apadrinar-colonia.png)

*Figura 7. Programa corporativo "Apadrina una Colonia" ($299/año), elegido para generar una transacción de prueba.*

![Resumen del apadrinamiento antes de confirmar](../images/Adopting/08-resumen-apadrinamiento.png)

*Figura 8. Resumen de "Tus Programas" con el total anual a pagar.*

![Formulario de confirmación del apadrinamiento](../images/Adopting/09-confirmar-apadrinamiento.png)

*Figura 9. Pantalla de confirmación, que advierte explícitamente: **"Esta es una web de laboratorio. Al confirmar se genera un certificado en PDF."***

![Histórico de apadrinamientos con el PDF disponible](../images/Adopting/10-historico-apadrinamientos-pdf.png)

*Figura 10. Transacción **TXN-1019** confirmada, con un botón **"Descargar PDF"** que corresponde a la factura/certificado del apadrinamiento.*

---

## 7. Explotación — Fase 2: Confirmación de la caché compartida

Se intercepta con Burp Suite la petición generada al pulsar "Descargar PDF":

```
GET /account/invoices/1019.pdf HTTP/1.1
```

![Petición GET a la factura en PDF](../images/Adopting/11-burpsuite-request-invoice-pdf.png)

*Figura 11. La petición incluye la cookie de sesión (`session=...`) y un token adicional (`hb_token=...`, un JWT), que es presumiblemente lo que el backend usa para verificar que la factura `1019` pertenece al usuario autenticado.*

La primera respuesta a esta petición incluye:

![Respuesta con X-Cache: MISS](../images/Adopting/12-burpsuite-respuesta-xcache-miss.png)

*Figura 12. Cabeceras de la respuesta: **`X-Cache: MISS`**, **`X-Cache-Key: /account/invoices/1019.pdf`** y, de forma contradictoria, **`Cache-Control: private, no-store`** — el backend de la aplicación indica correctamente que esta respuesta **no debería almacenarse en ninguna caché**, precisamente por tratarse de un documento privado.*

El detalle crítico está en el valor de `X-Cache-Key`: **es únicamente la ruta de la URL**, sin ningún componente derivado de la sesión, el usuario o el token de autorización. Esto sugiere que la capa de caché intermedia **ignora la directiva `Cache-Control: private, no-store`** del backend y decide cachear igualmente, usando solo el *path* como clave.

Al repetir exactamente la misma petición una segunda vez:

![Respuesta con X-Cache: HIT](../images/Adopting/13-burpsuite-respuesta-xcache-hit.png)

*Figura 13. La respuesta ahora muestra **`X-Cache: HIT`** y **`Age: 6`** (segundos desde que se almacenó en caché), confirmando que, en efecto, la segunda petición **no llegó al backend**: fue respondida directamente por la caché compartida, sin volver a validar sesión, cookies ni autorización.*

Esto demuestra la vulnerabilidad en su forma más simple: **cualquier petición idéntica a esta ruta recibirá el mismo contenido cacheado**, independientemente de quién la realice o de si tiene permiso para verlo. El objetivo pasa entonces a ser claro: encontrar o forzar la existencia, en esa misma caché, de un recurso privado perteneciente a un usuario con privilegios elevados.

---

## 8. Explotación — Fase 3: Descubrimiento del recurso restringido con Burp Match & Replace

Antes de poder aprovechar la caché para leer contenido ajeno, es necesario averiguar **qué recurso** interesa leer. Para ello se analiza la respuesta del *endpoint* que informa el rol de la sesión actual:

```
GET /api/auth/me HTTP/1.1
```

![Petición y respuesta de /api/auth/me](../images/Adopting/14-burpsuite-request-auth-me.png)

*Figura 14. La respuesta JSON confirma el rol actual: **`"role":"user"`**. La interfaz web, al parecer, decide qué menús y botones mostrar según este campo, evaluado en el propio navegador (*client-side rendering*).*

Para comprobar si existen vistas o botones ocultos condicionados por este campo, se configura en Burp Suite una regla de **Match and Replace** que intercepta y modifica, al vuelo, cualquier respuesta que contenga ese rol:

![Configuración de la regla Match and Replace](../images/Adopting/15-burpsuite-configuracion-match-replace.png)

*Figura 15. Regla configurada sobre el **cuerpo de la respuesta (Response body)**: se reemplaza el texto literal **`"role":"user",`** por **`"role":"admin",`** en cualquier respuesta que pase por el proxy de Burp Suite.*

Al recargar la aplicación con esta regla activa, aparece un nuevo menú y una nueva tarjeta en el panel de usuario:

![Panel con el rol de administrador aparentemente activo](../images/Adopting/16-panel-operaciones-desbloqueado.png)

*Figura 16. Aparecen un nuevo ítem de menú **"Operaciones"** y una tarjeta **"Panel de Operaciones"**, ocultos previamente para el rol `user`.*

Al entrar a ese panel:

![Panel de Operaciones con el informe restringido listado](../images/Adopting/17-panel-operaciones-informes-internos.png)

*Figura 17. El propio panel es honesto sobre sus límites: **"El backend rechazó esta vista (HTTP 403). Showing the last known internal-reports manifest from the bundled UI cache."** Es decir, la suplantación del rol **únicamente engaña al *frontend*** —que muestra una lista de informes empaquetada de forma estática en el propio código de la interfaz—, pero **no logra engañar al backend real**, que sigue rechazando la petición con un 403 cuando la aplicación intenta cargar datos en vivo. Aun así, esta lista revela la ruta exacta del recurso que interesa: **`/internal/credentials-report.pdf`**, marcado como **RESTRINGIDO**.*

Se confirma que el backend, efectivamente, sigue protegido frente a esta ruta, sin importar la manipulación de Burp Suite:

![Intento directo de acceso al PDF restringido](../images/Adopting/18-acceso-directo-pdf-admin-required.png)

*Figura 18. Al visitar directamente `http://172.17.0.2:2300/internal/credentials-report.pdf` con la sesión de `user`, la respuesta es **`{"error": "admin required"}`**. Esto confirma que la suplantación de rol con Match & Replace sirvió únicamente para **descubrir la existencia y la ruta exacta** de un recurso restringido, no para sortear su control de acceso real.*

---

## 9. Explotación — Fase 4: Abuso de la caché para leer el recurso restringido

Con la ruta exacta del recurso (`/internal/credentials-report.pdf`) y sabiendo que la capa de caché no distingue entre usuarios, el paso final consiste en conseguir que **alguien con privilegios de administrador** cargue esa URL, de forma que la caché la almacene con una respuesta válida y autorizada. El **Centro de Ayuda** de la aplicación ofrece exactamente ese mecanismo:

![Formulario del Centro de Ayuda con campo de URL](../images/Adopting/19-centro-ayuda-formulario-ticket.png)

*Figura 19. El formulario de soporte incluye un campo **"URL del documento"**, acompañado del aviso: **"A Adopta un Pingüino agente de soporte will open the provided URL in their secure browser to review supporting evidence."*** Esto implica la existencia de un agente (bot o analista) con cuenta de administrador que visitará cualquier URL del propio dominio que se le indique.*

Se envía un ticket legítimo en apariencia (sobre fotos no recibidas), adjuntando como "documento de respaldo" la URL del recurso restringido: `http://172.17.0.2:2300/internal/credentials-report.pdf`.

Tras un tiempo, el ticket se marca como revisado:

![Ticket marcado como REVIEWED](../images/Adopting/20-ticket-marcado-reviewed.png)

*Figura 20. El estado del ticket cambia a **REVIEWED**, lo que indica que el agente de soporte (con privilegios de administrador) efectivamente abrió la URL proporcionada — y, al hacerlo con una sesión autorizada, su respuesta (200 OK con el PDF completo) queda almacenada en la caché compartida bajo la clave `/internal/credentials-report.pdf`, sin ningún componente de sesión.*

Acto seguido, se solicita la **misma ruta exacta**, ahora desde la sesión de `user` sin privilegios:

![Contenido del PDF de credenciales filtrado](../images/Adopting/21-contenido-pdf-credenciales-filtradas.png)

*Figura 21. La petición recibe directamente de la caché (sin pasar por el control de autorización del backend) el documento **"Auditoría de Credenciales · Q2"**, que contiene credenciales activas de varios servicios internos. Entre ellas destaca: servicio **`sftp-fotos-colonia`**, identidad **`pingu`**, token/secreto **`chocolate`** — una credencial de acceso **SSH** válida en el sistema operativo subyacente.*

---

## 10. Acceso inicial por SSH

Con las credenciales filtradas, se inicia sesión directamente por SSH:

```bash
ssh pingu@172.17.0.2
```

![Conexión SSH exitosa con el usuario pingu](../images/Adopting/22-conexion-ssh-pingu.png)

*Figura 22. Inicio de sesión SSH exitoso como `pingu`, sobre un sistema que se identifica a sí mismo explícitamente como **"Welcome to Alpine!"** — un dato que resultará determinante más adelante en el análisis de la escalada de privilegios.*

---

## 11. Intento de escalada de privilegios: `/etc/passwd` escribible

### 11.1 Enumeración de permisos

Una vez dentro, se confirma la ubicación del usuario y sus grupos:

![Verificación del directorio home](../images/Adopting/23-comando-pwd-home-pingu.png)

*Figura 23. El usuario `pingu` opera desde `/home/pingu`.*

![Listado de permisos en el home de pingu](../images/Adopting/24-listado-home-pingu-permisos.png)

*Figura 24. El directorio `/home/pingu` pertenece al grupo **`pinguinos`**, el mismo grupo que aparecerá como propietario de `/etc/passwd`.*

Al listar el contenido de `/etc/passwd`:

```bash
cat /etc/passwd
```

![Contenido de /etc/passwd](../images/Adopting/25-contenido-etc-passwd-inicial.png)

*Figura 25. El archivo es legible sin restricciones (`/etc` permite lectura/ejecución y el archivo es legible por todos). Se identifican las cuentas `root` (UID 0), `node` (UID 1000) y `pingu` (UID 1001). La línea de `root` es **`root:x:0:0:root:/root:/bin/sh`**: el carácter **`x`** en el segundo campo indica que la contraseña real está almacenada (y protegida) en **`/etc/shadow`**, no en este archivo.*

Al revisar los permisos del propio archivo:

```bash
ls -l /etc/passwd
```

![Permisos del archivo /etc/passwd](../images/Adopting/26-permisos-etc-passwd.png)

*Figura 26. Resultado: **`-rw-rw-r-- 1 root pinguinos 777 May 23 2026 /etc/passwd`**.*

**Interpretación de la salida:**

- `-rw-rw-r--`: el propietario (`root`) tiene lectura y escritura; el grupo (`pinguinos`) tiene lectura **y escritura**; el resto de usuarios solo tiene lectura.
- `root`: propietario del archivo.
- `pinguinos`: grupo propietario.
- `777`: tamaño del archivo en bytes (no confundir con permisos).

Como `pingu` pertenece al grupo `pinguinos`, **tiene permiso de escritura sobre `/etc/passwd`**. Esta es la vulnerabilidad sobre la que gira el intento de escalada: en sistemas Unix tradicionales (sin `/etc/shadow`), el segundo campo de cada línea de `/etc/passwd` contiene directamente el hash de la contraseña, por lo que poder escribir ese archivo equivale, en teoría, a poder **definir contraseñas y crear cuentas con cualquier UID**, incluyendo `UID=0` (root).

### 11.2 Primer intento: mover la línea de `root` con `grep` + `echo`

```bash
grep -v '^root:' /etc/passwd > /tmp/passwd.tmp
echo 'root::0:0:root:/root:/bin/sh' >> /tmp/passwd.tmp
cat /tmp/passwd.tmp > /etc/passwd
cat /etc/passwd
```

Este procedimiento elimina la línea original de `root`, y añade al final una nueva línea equivalente pero con el **campo de contraseña vacío** (`root::...`), lo que en un sistema sin *shadow* equivaldría a una cuenta **sin contraseña**.

![Resultado del intento grep + echo](../images/Adopting/27-intento-grep-echo-modificacion.png)

*Figura 27. El archivo se reescribe correctamente: se observa el intento previo fallido (**`su: incorrect password`**) y, tras la modificación, `cat /etc/passwd` confirma una única línea **`root::0:0:root:/root:/bin/sh`** (el resto de usuarios quedó fuera de esta captura, pero el archivo completo se muestra en la siguiente figura).*

![Archivo /etc/passwd completo tras el primer intento](../images/Adopting/28-intento-grep-echo-resultado-completo.png)

*Figura 28. Nótese además el mensaje **`-sh: perl: not found`**, confirmando que Perl no está disponible en este contenedor (de ahí que más adelante se recurra a `awk`). El archivo completo muestra correctamente todas las cuentas originales, con `root` reubicado al final y con contraseña vacía.*

Al intentar `su root` con este archivo, el resultado es **`su: incorrect password`** (visible al inicio de la Figura 27, correspondiente a este mismo intento).

### 11.3 Segundo intento: modificar el campo en su posición original con `awk`

Ante la sospecha de que mover la línea de `root` al final del archivo pudiera influir en el resultado, se repite el mismo objetivo (vaciar la contraseña) pero **sin reordenar el archivo**, usando `awk` para editar únicamente el campo 2 de la línea correspondiente a `root`, dejándola en su posición original:

```bash
awk -F: 'BEGIN{OFS=":"} $1=="root"{$2=""} {print}' /etc/passwd > /tmp/passwd.tmp
cat /tmp/passwd.tmp > /etc/passwd
cat /etc/passwd
```

![Resultado del intento con awk](../images/Adopting/29-intento-awk-modificacion.png)

*Figura 29. El archivo queda correctamente modificado, con `root::0:0:root:/root:/bin/sh` en su posición original (primera línea) y el resto de cuentas intactas. El mensaje **`su: incorrect password`** visible al inicio de esta captura corresponde, de nuevo, al intento anterior con el archivo reordenado, confirmando que el orden de la línea no fue la causa del fallo.*

El resultado, una vez más, es el mismo rechazo de autenticación.

### 11.4 Tercer intento (descartado): sobrescritura total con `printf`

Como prueba adicional, se sobrescribe por completo el archivo con una única línea, en un intento de eliminar cualquier posible interferencia de otras cuentas:

```bash
printf 'root::0:0:root:/root:/bin/sh\n' > /etc/passwd
```

Este método deja el archivo con una sola línea y `root` sin contraseña, pero **destruye las cuentas de `node` y `pingu`**, y el acceso como `root` sigue sin concederse. Se descarta de inmediato por ser además destructivo e innecesario.

### 11.5 Intento definitivo: inyección de una cuenta nueva con `UID=0`

Tras varios fallos con la contraseña vacía, se cambia de estrategia: en lugar de modificar la cuenta existente de `root`, se **añade una cuenta completamente nueva** con `UID=0` y `GID=0` (equivalentes a root) y una contraseña **real y conocida**, generando su hash correctamente con `openssl`:

```bash
openssl passwd -6 -salt 'spo0ka' 'sp0kareal'
echo 'spo0ka:$6$spo0ka$<HASH>:0:0::/root:/bin/bash' >> /etc/passwd
tail -n 1 /etc/passwd   # verificar que la línea se añadió
su - spo0ka
```

**Explicación paso a paso:**

- `openssl passwd -6 -salt 'spo0ka' 'sp0kareal'`: genera un hash **SHA-512** (`-6`) de la contraseña `sp0kareal`, usando `spo0ka` como sal.
- `echo '...' >> /etc/passwd`: **añade** (no sobrescribe) una nueva línea al final del archivo, con nombre de usuario `spo0ka`, el hash generado, `UID=0` y `GID=0` (permisos totales de root), sin campo GECOS, directorio `/root` y shell `/bin/bash`.
- A diferencia de los intentos anteriores, aquí **sí existe una contraseña real** (no vacía) asociada a la cuenta, por lo que en teoría no debería depender de una política que rechace contraseñas en blanco.

![Intento final: su spo0ka](../images/Adopting/30-intento-final-su-spo0ka-fallido.png)

*Figura 30. A pesar de la contraseña real y el `UID=0` correctamente asignado, el resultado es, una vez más: **`su: incorrect password`**.*

Este último resultado —fallando incluso con una contraseña válida y un hash generado correctamente— es la pieza clave que permite entender la causa raíz real del problema, explicada a continuación.

---

## 12. Análisis: por qué la escalada de privilegios no llegó a completarse

Esta sección responde, de forma directa y completa, a la pregunta central de este reporte: **¿por qué, a pesar de tener permiso de escritura confirmado sobre `/etc/passwd` y haber aplicado correctamente varias técnicas clásicas de escalada de privilegios, ninguna logró finalmente obtener una shell de root?**

### 12.1 La suposición de partida (válida en sistemas *sin* `/etc/shadow`)

La técnica de "escalar privilegios mediante un `/etc/passwd` escribible" es un clásico de la seguridad en sistemas Unix/Linux, documentado incluso en bases de datos como GTFOBins. Su fundamento es el siguiente: en los sistemas Unix más antiguos, **no existía `/etc/shadow`**, y el segundo campo de cada línea de `/etc/passwd` contenía **directamente** el hash (o texto plano, en los sistemas más primitivos) de la contraseña del usuario. Bajo ese modelo, si un atacante podía escribir ese archivo, podía:

- Vaciar el campo de contraseña de `root` (`root::...`), lo que muchos sistemas interpretaban como **"sin contraseña"**, permitiendo `su root` sin credenciales.
- O añadir una cuenta nueva con `UID=0`, heredando automáticamente todos los privilegios de root, sin tener que tocar la cuenta `root` original.

Ambas variantes se aplicaron correctamente en este laboratorio (secciones 11.2 a 11.5), y en un sistema sin *shadow* **habrían funcionado**.

### 12.2 La realidad del entorno: Alpine Linux con BusyBox y `/etc/shadow` activo

El mensaje de bienvenida de la sesión SSH (Figura 22) ya lo advertía: **"Welcome to Alpine!"**. Alpine Linux no utiliza la *glibc* ni las utilidades GNU *shadow-utils* tradicionales, sino **BusyBox**, un conjunto de utilidades Unix compactas (incluyendo su propia implementación de `su`, `login` y `passwd`) pensado para entornos mínimos, como contenedores.

Tanto BusyBox como cualquier sistema Linux moderno con el paquete *shadow* instalado (que es el caso aquí, como ya delataba el carácter `x` en el campo de contraseña de `root` observado en la Figura 25) **no usan el segundo campo de `/etc/passwd` para la autenticación**. Ese campo se conserva únicamente por compatibilidad histórica con el formato de archivo, pero su contenido real (el hash) vive en **`/etc/shadow`**, un archivo separado con permisos mucho más restrictivos, normalmente:

```
-rw-r----- 1 root shadow ... /etc/shadow
```

Es decir, solo **root** y los miembros del grupo **`shadow`** pueden siquiera **leer** ese archivo, y mucho menos escribirlo. El usuario `pingu` pertenece al grupo `pinguinos` (con permiso de escritura sobre `/etc/passwd`), pero **no** pertenece al grupo `shadow`, por lo que cualquier intento de escribir en `/etc/shadow` habría sido rechazado con un `Permission denied`.

Esto explica, de forma coherente, **por qué los cuatro intentos fallaron exactamente de la misma manera** (`su: incorrect password`), sin importar qué truco se aplicara sobre `/etc/passwd`:

| Intento | Qué se modificó en `/etc/passwd` | Por qué igual falló |
|---|---|---|
| `grep` + `echo` (§11.2) | Campo de contraseña de `root` vaciado, línea movida al final. | BusyBox/shadow **ignora por completo** el campo de contraseña de `/etc/passwd` cuando existe `/etc/shadow`; el reordenamiento de la línea tampoco influye, ya que la búsqueda de la cuenta se hace por nombre de usuario, no por posición. |
| `awk` (§11.3) | Campo de contraseña de `root` vaciado, sin mover la línea. | Mismo motivo: el campo editado simplemente no se consulta para la autenticación. |
| `printf` (§11.4) | Archivo sobrescrito con una única línea de `root` sin contraseña. | Mismo motivo, además de ser destructivo para las demás cuentas. |
| `openssl` + cuenta `spo0ka` (§11.5) | Cuenta nueva con `UID=0` y un **hash SHA-512 real y válido** en `/etc/passwd`. | Aunque el hash es perfectamente correcto, BusyBox **busca la entrada de `spo0ka` en `/etc/shadow`, no en `/etc/passwd`**. Como `spo0ka` no existe en `/etc/shadow` (y no hay forma de crearla sin permisos de escritura sobre ese archivo), la rutina de autenticación no encuentra ningún hash contra el cual comparar, y rechaza el acceso de la misma forma que lo haría ante una contraseña incorrecta. |

En otras palabras: **el campo de contraseña en `/etc/passwd` se ha vuelto, en la práctica, un campo casi decorativo** en cualquier sistema Linux moderno (Alpine incluido) que tenga *shadow* habilitado. El archivo `/etc/passwd` sigue siendo crítico para otras cosas —define qué UID y GID tiene cada usuario, su directorio home y su shell—, pero **la verificación de la contraseña en sí ocurre siempre contra `/etc/shadow`**, sin excepciones, independientemente de lo que se escriba en el segundo campo de `/etc/passwd`.

### 12.3 ¿Hubo entonces algún impacto real de escribir `/etc/passwd`?

Sí, parcialmente, y es importante no confundir "el exploit específico no llegó a obtener una shell de root" con "la vulnerabilidad no tiene impacto". Tener escritura sobre `/etc/passwd` sigue siendo grave, porque ese archivo controla:

- **Qué UID/GID tiene cada cuenta** — se pudo, de hecho, crear una cuenta `spo0ka` con `UID=0`/`GID=0`, lo cual el sistema trataría como "root" en términos de permisos de archivos, procesos y *namespaces*, **si se lograra iniciar sesión con ella por cualquier otro medio** (por ejemplo, si existiera acceso SSH directo sin depender de `su`/PAM/BusyBox, o una clave pública añadida a `/root/.ssh/authorized_keys` mediante otra vía).
- **El directorio home y la shell asignada a cada cuenta** — permitiendo, en otros escenarios, redirigir el home de un usuario privilegiado hacia una ubicación controlada por el atacante.

Lo que específicamente **no** se logró en este laboratorio fue el vector más directo y esperado —autenticarse con `su`— precisamente porque ese comando, al depender de *shadow*, no es sensible a los cambios hechos únicamente en `/etc/passwd`.

### 12.4 Qué habría sido necesario para completar la escalada

Para que esta vulnerabilidad culminara en una shell de root en este entorno concreto, habría hecho falta alguna de las siguientes condiciones, ninguna de las cuales estaba presente:

1. **Permiso de escritura también sobre `/etc/shadow`** (por ejemplo, si `pingu` perteneciera también al grupo `shadow`), permitiendo añadir directamente la línea correspondiente a `spo0ka` (o vaciar la de `root`) en ese archivo.
2. **Un mecanismo de autenticación alternativo que sí consulte `/etc/passwd`** de forma directa (poco común en instalaciones modernas, pero existente en configuraciones muy antiguas o deliberadamente inseguras).
3. **Una vía de acceso que no pase por `su`/PAM/BusyBox-login en absoluto** — por ejemplo, si el servicio SSH aceptase autenticación por clave pública y el atacante pudiera escribir en `/root/.ssh/authorized_keys` (lo cual tampoco se evaluó como parte de este reto, ya que el foco declarado del laboratorio era específicamente `/etc/passwd`).

Ninguna de estas condiciones estaba disponible en la máquina, por lo que la cadena de explotación, aunque técnicamente correcta en cada uno de sus pasos individuales, **se detiene en este punto**: se logró demostrar la escritura arbitraria sobre `/etc/passwd` y la creación de una cuenta con `UID=0`, pero no la obtención efectiva de una sesión con privilegios de root.

---

## 13. Resultado

La cadena de ataque de este laboratorio se completó de la siguiente manera:

1. **Reconocimiento** con Nmap → SSH (22) y aplicación web (2300), con indicios tempranos de una caché intermedia (`X-Cache`).
2. **Identificación de Web Cache Deception**: la caché compartida usa únicamente el *path* de la URL (`X-Cache-Key`) como clave, ignorando la directiva `Cache-Control: private, no-store` del backend.
3. **Descubrimiento de un recurso restringido** (`/internal/credentials-report.pdf`) mediante la manipulación del *frontend* con Burp Match & Replace, confirmando que esta técnica **solo engaña a la interfaz**, no al backend (que sigue devolviendo 403).
4. **Explotación exitosa de la caché**: mediante un ticket de soporte, se indujo a un agente con privilegios de administrador a visitar la URL restringida, quedando su respuesta autorizada almacenada en caché; una petición posterior, idéntica, devolvió esa misma respuesta (`X-Cache: HIT`) sin pasar por el control de acceso del backend, filtrando un documento de auditoría con credenciales de servicio.
5. **Acceso SSH** exitoso con una de las credenciales filtradas (`pingu` / `chocolate`).
6. **Confirmación de un `/etc/passwd` escribible** por pertenencia al grupo `pinguinos`.
7. **Intentos de escalada de privilegios** mediante cuatro variantes distintas (vaciar la contraseña de `root` en dos posiciones del archivo, sobrescritura completa, e inyección de una cuenta nueva con `UID=0` y contraseña real), **todos ellos rechazados** con `su: incorrect password`.
8. **Causa raíz identificada**: el sistema es **Alpine Linux con BusyBox** y `/etc/shadow` activo; la autenticación de `su` nunca consulta el campo de contraseña de `/etc/passwd`, por lo que ninguna modificación exclusiva de ese archivo puede, por sí sola, conceder acceso como root en este entorno.

**En conclusión, este laboratorio se completó de forma parcial:** se logró explotar con éxito la vulnerabilidad principal (caché web compartida mal configurada) para filtrar información sensible y obtener acceso inicial por SSH, pero la fase de escalada de privilegios a través de `/etc/passwd` **no llegó a concretarse en una shell de root**, por una limitación estructural del sistema operativo (dependencia de `/etc/shadow`) y no por un error en la ejecución de la técnica.

## 14. Conclusión

Este laboratorio deja dos aprendizajes bien diferenciados. El primero, sobre **cachés web mal configuradas**: una capa de caché que decide qué almacenar basándose únicamente en la ruta de la URL, ignorando las cabeceras `Cache-Control` del propio backend y sin incluir ningún componente de identidad en su clave, puede convertirse en un mecanismo de filtración de datos (o incluso de *bypass* de autorización) tan efectivo como una vulnerabilidad de control de acceso directa — y es particularmente peligrosa porque puede combinarse con técnicas de ingeniería social (como un ticket de soporte) para inducir a una cuenta legítima con privilegios a "alimentar" la caché con contenido que, de otro modo, sería inaccesible.

El segundo aprendizaje, igual de valioso, es sobre los **límites reales de la técnica de `/etc/passwd` escribible**: es un error común asumir que cualquier sistema Linux seguirá respondiendo igual que los Unix clásicos ante esta vulnerabilidad. En distribuciones modernas con `/etc/shadow` habilitado —y Alpine/BusyBox no es una excepción—, el campo de contraseña de `/etc/passwd` es, a todos los efectos prácticos, ignorado por las rutinas de autenticación. Comprender esta distinción es tan importante como saber ejecutar la técnica en sí: permite reconocer, de forma rápida y fundamentada, cuándo una vulnerabilidad de escritura sobre `/etc/passwd` es explotable de principio a fin y cuándo, en cambio, requiere adicionalmente acceso de escritura sobre `/etc/shadow` (u otra vía de autenticación alternativa) para traducirse en una shell de root.

Como medidas de mitigación se recomienda:

- **Para la caché web:** incluir en la clave de caché (`cache key`) cualquier componente que determine un contenido distinto por usuario (cookie de sesión, cabecera de autorización), o deshabilitar explícitamente el cacheo en rutas que sirvan contenido privado, respetando siempre `Cache-Control: private, no-store` en la capa de *reverse proxy*/CDN.
- **Para los bots o agentes automatizados de soporte:** nunca otorgar a un proceso automatizado credenciales con privilegios de administrador para "revisar" URLs proporcionadas por usuarios no confiables; si es imprescindible, aislar esa navegación en un contexto sin sesión autenticada, o limitarla a dominios/rutas en una lista blanca muy restrictiva.
- **Para el control de acceso basado en roles:** nunca confiar en el rol devuelto al *frontend* para decidir qué se muestra ni, mucho menos, para autorizar el acceso a datos; toda decisión de autorización debe validarse en el backend, en cada petición, independientemente de lo que la interfaz visual sugiera.
- **Para los permisos de `/etc/passwd`:** este archivo debería pertenecer únicamente a `root:root` con permisos `644` (lectura para todos, escritura solo para root); ningún grupo de aplicación (como `pinguinos` en este laboratorio) debería tener permiso de escritura sobre archivos críticos del sistema.
- **Revisión de permisos de grupo de forma periódica:** auditar qué grupos tienen acceso de escritura a archivos sensibles (`/etc/passwd`, `/etc/shadow`, `/etc/sudoers`, binarios con SUID) es una práctica de higiene básica que habría detectado esta mala configuración antes de que pudiera ser explotada.

---

**Agradecimientos:** a **dani_kl** y **adrir86**, cuyos *write-ups* públicos del laboratorio permitieron entender que el procedimiento de escalada no estaba mal ejecutado, sino que la diferencia de comportamiento se debía específicamente a la distribución de Linux (Alpine/BusyBox) utilizada en este entorno.

*Reporte elaborado como parte de la práctica "Adopting" (Medio).*
