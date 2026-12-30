# Reporte de Práctica — Race

**Plataforma:** DockerLabs
**Dificultad:** Medio
**Autor del laboratorio:** El Pingüino de Mario
**Categoría:** Race Condition (condición de carrera) y escalada de privilegios vía TOCTOU
**Herramientas utilizadas:** Nmap, Burp Suite (Repeater, Tab Groups, Send in parallel), SSH

---

## 1. Objetivo

Para esta práctica se utiliza el laboratorio **Race**, construido alrededor de un único concepto de seguridad trabajado en tres escenarios progresivos: la **condición de carrera (race condition)**. El objetivo es comprender cómo la falta de sincronización (*atomicidad*) entre la verificación de una condición y su aplicación puede ser abusada para superar límites de uso, duplicar saldos y comprar productos sin fondos suficientes, y finalmente aplicar el mismo principio a nivel de sistema operativo para leer un archivo protegido de **root** y escalar privilegios.

![Ficha del laboratorio Race](../images/Race/01-tarjeta-maquina-race.png)

*Figura 1. Ficha de la práctica "Race" en la plataforma, clasificada con dificultad **Medio** y publicada por El Pingüino de Mario.*

---

## 2. Despliegue del laboratorio

Se despliega la máquina vulnerable mediante el script de despliegue automático:

```bash
sudo bash auto_deploy.sh race.tar
```

![Despliegue del contenedor Race](../images/Race/02-despliegue-maquina-dockerlabs.png)

*Figura 2. Despliegue del contenedor Docker del laboratorio Race. La herramienta asigna la dirección **172.17.0.2** como IP de la máquina objetivo.*

---

## 3. Reconocimiento (Escaneo de puertos y servicios)

Se realiza un escaneo completo de puertos con Nmap:

```bash
sudo nmap -p- -sS -sC -sV -T5 -n -vvv -Pn 172.17.0.2
```

**Desglose flag por flag**

| Componente | Función | Impacto práctico |
|---|---|---|
| `sudo` | Ejecuta Nmap como root | Requerido para enviar paquetes *raw* (SYN en `-sS`) y sondas de bajo nivel. |
| `-p-` | **Todos los puertos TCP** (1-65535) | Cubre puertos altos o no estándar que quedan fuera del top ~1,000 por defecto. |
| `-sS` | **TCP SYN scan** (*half-open*) | Envía SYN y corta con RST ante SYN/ACK; rápido y evita completar el *handshake*. |
| `-sC` | **Default NSE scripts** | Ejecuta scripts seguros por defecto sobre puertos abiertos (banners, cabeceras, títulos). |
| `-sV` | **Version detection** | Envía sondas adicionales para identificar el *daemon* y su versión exacta. |
| `-T5` | **Timing template 5** (*insane*) | Minimiza *timeouts* y reintentos; acelera el barrido pero arriesga pérdidas o saturación. |
| `-n` | **No DNS resolution** | Omite consultas PTR inversas para no frenar en redes internas o contenedores. |
| `-vvv` | **Very verbose** (nivel 3) | Imprime puertos descubiertos, cambios de estado y ejecución de scripts en vivo. |
| `-Pn` | **Treat host as online** | Salta el ping/ARP inicial y asume `172.17.0.2` activo aunque bloquee ICMP. |
| `172.17.0.2` | **Objetivo** | IPv4 del contenedor o host a auditar. |

![Inicio del escaneo Nmap](../images/Race/03-escaneo-nmap-inicio.png)

*Figura 3. Lanzamiento del escaneo contra **172.17.0.2**, con carga de 158 scripts NSE.*

![Resultado del escaneo Nmap](../images/Race/04-resultado-nmap-puertos.png)

*Figura 4. Resultado del escaneo: el puerto **22/tcp** expone **OpenSSH 10.0p2** sobre Debian y el puerto **5000/tcp** expone un servidor **Werkzeug 3.1.4 (Python 3.13.5)** — el servidor de desarrollo de Flask — con el título HTTP **"SaaS Dashboard - Free Tier"**.*

---

## 4. Reconocimiento de la aplicación web

Al visitar `http://172.17.0.2:5000/` se presenta un panel llamado **"Mi SaaS Dashboard"**, en un plan **Free** que limita el uso a **3 acciones mensuales** mediante un botón **"Ejecutar Acción"**. También se ofrece un botón **"Actualizar a Premium"**.

![Panel SaaS Dashboard en plan gratuito](../images/Race/05-pagina-saas-dashboard-free.png)

*Figura 5. Dashboard del laboratorio: el plan **FREE** permite únicamente **3 de 3 acciones** mensuales antes de bloquear el botón "Ejecutar Acción".*

---

## 5. Fundamentos de la vulnerabilidad: Race Condition

Una **race condition** (condición de carrera) en ciberseguridad ocurre cuando el resultado o la seguridad de un sistema dependen del **orden o la sincronización temporal** en que se ejecutan dos o más procesos, hilos o peticiones concurrentes sobre un recurso compartido. Si un atacante logra colarse en esa ventana de tiempo antes de que termine una validación o actualización, puede alterar el estado esperado del sistema.

En aplicaciones web, el patrón típico vulnerable es:

1. El servidor **lee** el estado actual de un recurso (por ejemplo, "acciones restantes: 1").
2. El servidor **verifica** una condición sobre ese estado (por ejemplo, "¿quedan acciones disponibles? Sí").
3. El servidor **ejecuta la acción** y **actualiza** el estado (por ejemplo, "acciones restantes: 0").

Si estos tres pasos no se ejecutan como una única operación **atómica** (indivisible), y en su lugar el servidor procesa varias peticiones en paralelo, es posible que **varias peticiones lean el mismo estado "antes" de que cualquiera de ellas lo actualice**, pasando todas la verificación del paso 2 aunque en teoría solo una debería haberlo logrado.

Para explotar esto desde el navegador o un proxy, se usa **Burp Suite**, concretamente la pestaña **Repeater**, aprovechando su capacidad de agrupar varias peticiones idénticas y enviarlas con **sincronización de último byte (*last-byte sync*)**, una técnica que retiene el envío de todas las peticiones hasta el último instante posible y las libera casi simultáneamente, maximizando la probabilidad de que el servidor las procese dentro de la misma ventana de carrera.

---

## 6. Explotación — Nivel 1: Bypass del límite de acciones (Free Tier)

### 6.1 Análisis de la petición con Burp Suite

Se intercepta el tráfico generado al pulsar el botón **"Ejecutar Acción"**:

![Historial de peticiones interceptadas](../images/Race/06-burpsuite-historial-post-click.png)

*Figura 6. El historial de Burp Suite muestra que cada clic genera una petición **`POST /click`**.*

![Petición POST /click interceptada](../images/Race/07-burpsuite-request-click.png)

*Figura 7. La petición no lleva cuerpo (*body*) ni parámetros: **`POST /click HTTP/1.1`** sin datos adicionales, por lo que la lógica de conteo de acciones depende completamente del estado guardado en el servidor (asociado a la sesión).*

### 6.2 Técnica de Burp Suite: agrupación de pestañas y envío en paralelo

Se envía la petición a **Repeater** y se duplica varias veces con `Ctrl + R`, generando 10 copias idénticas:

![Diez pestañas duplicadas en Repeater](../images/Race/08-burpsuite-10-pestanas-duplicadas.png)

*Figura 8. Diez pestañas de Repeater, cada una con una copia exacta de la petición `POST /click`.*

Para que Burp Suite trate estas 10 peticiones como un conjunto a disparar simultáneamente, se agrupan mediante la opción **"New tab group"**:

![Menú para crear un nuevo grupo de pestañas](../images/Race/09-menu-new-tab-group.png)

*Figura 9. Menú contextual de Repeater con la opción **"New tab group"**.*

![Selección de todas las pestañas para el grupo](../images/Race/10-creacion-grupo-seleccion-pestanas.png)

*Figura 10. Se seleccionan (**"Select all"**) las 10 pestañas para incluirlas en el nuevo grupo.*

![Grupo 1 creado con las 10 pestañas](../images/Race/11-grupo1-creado-10-pestanas.png)

*Figura 11. El grupo queda creado, agrupando visualmente las 10 peticiones bajo una sola pestaña de grupo.*

El último paso es indicar a Burp Suite **cómo** debe enviar las peticiones del grupo. Por defecto se envían una por una; se cambia esta opción desde el menú desplegable junto al botón **Send**:

![Opciones de envío del grupo](../images/Race/12-opciones-envio-grupo-parallel.png)

*Figura 12. Opciones disponibles: enviar en secuencia (una conexión, o conexiones separadas) o **"Send group in parallel (last-byte sync)"** — esta última es la que habilita técnicamente el ataque de condición de carrera, reteniendo el último byte de cada petición hasta que todas estén listas y liberándolas casi al mismo tiempo.*

![Grupo configurado para envío en paralelo](../images/Race/13-grupo-listo-send-parallel.png)

*Figura 13. El botón cambia a **"Send group (parallel)"**, confirmando que las 10 peticiones se dispararán de forma sincronizada.*

### 6.3 Resultado

Al enviar el grupo, el servidor responde con éxito en las 10 peticiones, aunque el límite declarado era de solo 3 acciones:

![Respuesta JSON de acción completada](../images/Race/14-respuesta-accion-completada.png)

*Figura 14. Cada una de las 10 peticiones recibe la respuesta **`{"message":"✅ Acción completada con éxito","status":"ok"}`**, ya que todas llegaron al servidor dentro de la misma ventana de carrera, antes de que cualquiera de ellas lograra incrementar y persistir el contador de acciones usadas.*

El dashboard confirma que el primer reto quedó resuelto, entregando las credenciales para el Nivel 2:

![Mensaje de nivel 1 completado](../images/Race/15-resultado-nivel1-completado.png)

*Figura 15. **"¡Enhorabuena! Has completado el primer reto."** Credenciales para el Nivel 2: usuario **`condition1`**, contraseña **`race1`**.*

---

## 7. Explotación — Nivel 2: Duplicación de saldo en el Billing Portal

Con las credenciales del Nivel 2 se accede a un **Billing Portal**, donde es posible canjear un código de bienvenida (`TRIAL-10`) que añade saldo a la cuenta, y comprar una suscripción **PRO** por $50.00/mes:

![Billing Portal con saldo en $0.00](../images/Race/16-billing-portal-nivel2.png)

*Figura 16. Estado inicial: saldo **$0.00**, cupón de bienvenida **`TRIAL-10`** disponible, suscripción PRO a **$50.00/mes**.*

### 7.1 Identificación de la petición de canje

Se intercepta la petición generada al canjear el cupón:

![Petición y respuesta del canje de cupón](../images/Race/17-burpsuite-request-redeem-cupon.png)

*Figura 17. Petición **`POST /level-2/redeem`** con cuerpo `{"code":"TRIAL-10"}`. La respuesta confirma **`"Cupón canjeado: +$10.00"`**. Al tratarse de un cupón pensado para canjearse una única vez, su lógica de validación (¿ya fue usado?) es el objetivo del ataque de carrera.*

### 7.2 Explotación

Se repite exactamente el mismo procedimiento que en el Nivel 1: se duplica la petición 10 veces, se agrupan todas las pestañas y se configura el envío en paralelo:

![Grupo de 10 peticiones de canje listas para enviar en paralelo](../images/Race/18-burpsuite-grupo-descuento-duplicado.png)

*Figura 18. Grupo **"Descuento omg"** con 10 copias de la petición de canje, configurado en **"Send group (parallel)"**.*

### 7.3 Resultado: saldo duplicado y compra de la suscripción

Al enviarse las 10 peticiones casi simultáneamente, el servidor valida cada una contra el estado "no canjeado todavía" antes de que ninguna alcance a marcarlo como usado, permitiendo que varias prosperen:

![Saldo incrementado a 90 dólares](../images/Race/19-resultado-saldo-90-dolares.png)

*Figura 19. El saldo pasa de **$0.00** a **$90.00** (9 de las 10 peticiones concurrentes lograron canjear el cupón de un solo uso antes de que el servidor registrara el primer canje).*

Con saldo suficiente, se adquiere la suscripción **PRO** ($50.00), desbloqueando el Nivel 3:

![Mensaje de nivel 2 completado](../images/Race/20-resultado-nivel2-completado.png)

*Figura 20. **"¡Enhorabuena! Has explotado la vulnerabilidad race condition."** Credenciales para el Nivel 3: usuario **`race`**, contraseña **`condition`**.*

---

## 8. Explotación — Nivel 3: Compra de Bitcoin sin fondos suficientes

El tercer escenario es una plataforma de trading simulada, **CoinTrade**, con un saldo inicial de **$1,000.00 USDT**:

![CoinTrade con balance inicial de 1000 USDT](../images/Race/21-cointrade-nivel3-balance-inicial.png)

*Figura 21. Balance inicial: **$1,000.00 USDT**, **0 BTC**. El precio de 1 BTC es exactamente **$1,000.00**, es decir, el saldo alcanza para una única compra.*

Al comprar 1 BTC, el saldo baja a $0.00 y cualquier intento adicional de compra es rechazado por falta de fondos:

![Saldo insuficiente tras la primera compra](../images/Race/22-cointrade-saldo-insuficiente.png)

*Figura 22. Tras la primera compra (**+1.00 BTC**), el saldo queda en **$0.00** y un segundo intento de compra es bloqueado con **"Saldo insuficiente. Necesitas 1000.00 USDT."***

### 8.1 Identificación de la petición de compra

Se intercepta la petición de compra:

![Petición y respuesta de compra de BTC](../images/Race/23-burpsuite-request-buy-btc.png)

*Figura 23. Petición **`POST /level-3/buy`** con cuerpo `{"amount":1}`. La respuesta confirma **`"Compra exitosa: 1 BTC"`**. Si el servidor valida "¿hay saldo suficiente?" y descuenta el saldo en dos pasos no atómicos, varias compras simultáneas pueden pasar la misma validación usando el mismo saldo de partida.*

### 8.2 Explotación

Se repite una vez más el mismo patrón: duplicar la petición de compra varias veces, agruparlas y enviarlas en paralelo:

![Creación del grupo MONEY con 10 peticiones de compra](../images/Race/24-creacion-grupo-money.png)

*Figura 24. Creación del grupo **"MONEY"**, seleccionando las 10 pestañas con la petición `POST /level-3/buy`.*

![Grupo MONEY configurado para envío en paralelo](../images/Race/25-grupo-money-send-parallel.png)

*Figura 25. El grupo **"MONEY"** queda listo con la opción **"Send group (parallel)"** activada.*

### 8.3 Resultado: acceso SSH

Al enviarse las 10 compras casi al mismo tiempo, varias de ellas pasan la verificación de saldo disponible usando el mismo balance inicial de $1,000, antes de que el servidor alcance a descontarlo tras la primera operación, permitiendo adquirir más BTC del que el saldo real permitía:

![Mensaje de nivel 3 completado con credenciales SSH](../images/Race/26-resultado-nivel3-completado.png)

*Figura 26. **"¡Enhorabuena! Has completado el último reto."** Credenciales de acceso SSH: usuario **`racebtc`**, contraseña **`chocolate`**.*

---

## 9. Acceso inicial por SSH

Con las credenciales obtenidas, se inicia sesión directamente por SSH:

```bash
ssh racebtc@172.17.0.2
```

![Conexión SSH exitosa con el usuario racebtc](../images/Race/27-conexion-ssh-racebtc.png)

*Figura 27. Inicio de sesión SSH exitoso como `racebtc`.*

---

## 10. Escalada de privilegios: Race Condition a nivel de sistema (TOCTOU)

Esta es la fase más importante del laboratorio: el mismo principio de condición de carrera explotado contra la aplicación web se aplica ahora directamente contra un **script del sistema operativo que se ejecuta como root**. A continuación se explica, con el mayor detalle posible y apoyándose en cada captura, **por qué existe la vulnerabilidad y por qué el exploit funciona**.

### 10.1 Enumeración inicial

Al listar el contenido del directorio personal del usuario `racebtc`, aparecen tres elementos:

![Listado de archivos en el home de racebtc](../images/Race/28-listado-archivos-home-racebtc.png)

*Figura 28. El directorio contiene **`README.txt`**, el directorio **`backup_me/`** (resaltado en azul) y el script **`privesc_exploit.sh`**.*

El archivo `README.txt` resume exactamente el objetivo y las pistas del reto final:

![Contenido de README.txt](../images/Race/29-contenido-readme-txt.png)

*Figura 29. El README indica el objetivo (leer `/root/flag.txt`) y cuatro pistas clave:*

```
OBJETIVO: Obtener acceso a /root/flag.txt

PISTAS:
1. Hay un script ejecutándose automáticamente como root
2. El script procesa archivos en: ~/backup_me/
3. Los resultados se guardan en: /tmp/backup_output.txt
4. El script espera 3 segundos antes de leer cada archivo (¡ventana de ataque!)

COMANDOS ÚTILES:
- Ver el script:   cat /usr/local/bin/backup_script.sh
- Ver el log:       cat /tmp/backup_output.txt
- Ver procesos:     ps aux | grep backup

EXPLOIT INCLUIDO:
./privesc_exploit.sh   (¡Solo ejecútalo!)
```

Siguiendo las pistas, se inspecciona primero el archivo de log:

```bash
cat /tmp/backup_output.txt
```

![Contenido inicial de backup_output.txt](../images/Race/30-contenido-backup-output-txt.png)

*Figura 30. El archivo de log confirma el encabezado **"Backup Script - Ejecutando como ROOT"**, y al tener permisos de lectura para cualquier usuario, cualquier cosa que el script escriba ahí (incluido el contenido de un archivo que haya leído) será visible para `racebtc`.*

Se confirma además, a nivel de proceso, que el script corre de forma continua con privilegios de **root**:

```bash
ps aux | grep backup
```

![Proceso backup_script.sh ejecutándose como root](../images/Race/31-proceso-backup-script-como-root.png)

*Figura 31. El proceso **`/bin/bash /usr/local/bin/backup_script.sh`** aparece con usuario propietario **`root`** (PID 8), confirmando que efectivamente corre con privilegios elevados y de forma persistente en segundo plano.*

### 10.2 Análisis del script vulnerable (`backup_script.sh`)

Se examina el código fuente completo del script:

```bash
cat /usr/local/bin/backup_script.sh
```

![Código completo de backup_script.sh](../images/Race/32-codigo-backup-script-sh.png)

*Figura 32. Contenido íntegro del script, que el propio código etiqueta como una demostración educativa de **TOCTOU (Time-Of-Check-Time-Of-Use)**.*

El script, reconstruido a partir de la captura, es el siguiente:

```bash
#!/bin/bash
# Vulnerable backup script - runs continuously in background as root
# Educational purpose: demonstrates TOCTOU (Time-Of-Check-Time-Of-Use) race condition

BACKUP_DIR="/var/backups/user_files"
USER_DIR="/home/racebtc/backup_me"
LOG_FILE="/tmp/backup_output.txt"

# Ensure directories exist
mkdir -p "$BACKUP_DIR"
mkdir -p "$USER_DIR"

# Make log world-readable
touch "$LOG_FILE"
chmod 666 "$LOG_FILE"

echo "==================================" > "$LOG_FILE"
echo "   Backup Script - Ejecutando como ROOT" >> "$LOG_FILE"
echo "==================================" >> "$LOG_FILE"
echo "" >> "$LOG_FILE"

# Run forever checking for files to backup
while true; do
    # Process files marked for backup by users
    for file in "$USER_DIR"/*; do
        if [ -e "$file" ]; then
            echo "[$(date '+%H:%M:%S')] Archivo encontrado: $file" >> "$LOG_FILE"

            # VULNERABLE: Race window of 3 seconds!
            echo "[$(date '+%H:%M:%S')] Esperando 3 segundos antes de procesar..." >> "$LOG_FILE"
            sleep 3

            # VULNERABLE: Read the file content without re-checking
            echo "[$(date '+%H:%M:%S')] Leyendo contenido del archivo..." >> "$LOG_FILE"
            if [ -f "$file" ]; then
                cat "$file" >> "$LOG_FILE" 2>&1
                echo "" >> "$LOG_FILE"
            fi

            # Clean up
            rm -f "$file" 2>/dev/null
            echo "[$(date '+%H:%M:%S')] Archivo procesado y eliminado" >> "$LOG_FILE"
            echo "-----------------------------------" >> "$LOG_FILE"
        fi
    done

    # Check every 5 seconds
    sleep 5
done
```

**Por qué este código es vulnerable: desglose paso a paso**

El script se ejecuta en un bucle infinito (`while true`) como **root**, y por cada archivo que encuentra dentro de `~/backup_me/` (un directorio propiedad de `racebtc`, el usuario de bajo privilegio) realiza, en este orden, tres operaciones separadas en el tiempo:

| Paso del script | Línea clave | Qué comprueba o hace | Momento (T) |
|---|---|---|---|
| **1. CHECK** (verificación) | `if [ -e "$file" ]; then` | Comprueba que el archivo **existe** en ese instante. | T = 0s |
| **2. Ventana de espera** | `sleep 3` | El script se detiene **3 segundos completos** sin hacer nada más. | T = 0s → T = 3s |
| **3. USE** (uso) | `if [ -f "$file" ]; then cat "$file" ...` | Vuelve a comprobar que es un archivo regular y **lee su contenido** con `cat`, confiando en que sigue siendo el mismo archivo que detectó en el paso 1. | T = 3s |

El nombre **TOCTOU (Time-Of-Check-To-Time-Of-Use)** describe exactamente este patrón: existe una ventana de tiempo entre el momento en que algo se **verifica** (*Time Of Check*, el `[ -e "$file" ]` inicial) y el momento en que ese algo se **usa** (*Time Of Use*, el `cat "$file"` final). El error de diseño es asumir que, durante esos 3 segundos de `sleep 3`, **nada relacionado con ese archivo puede cambiar** — pero `$file` es solo una ruta (un nombre) dentro de un directorio que pertenece al propio usuario `racebtc`, quien tiene permisos de escritura totales sobre él.

Esto significa que, durante la ventana de 3 segundos:

- `racebtc` puede **borrar** el archivo original.
- `racebtc` puede **crear un nuevo archivo con el mismo nombre**, incluyendo un **enlace simbólico (symlink)** que apunte a cualquier otra ruta del sistema — por ejemplo, a `/root/flag.txt`.
- Cuando el script root ejecuta `cat "$file"`, el sistema operativo sigue el symlink de forma transparente y lee el **archivo al que apunta**, no el nombre original. Como el proceso que ejecuta `cat` es **root**, tiene permiso de lectura sobre `/root/flag.txt` aunque `racebtc` jamás podría leerlo directamente.
- El resultado de ese `cat` se vuelca con `>> "$LOG_FILE"` en `/tmp/backup_output.txt`, un archivo con permisos **`666`** (lectura y escritura para **todos** los usuarios del sistema), por lo que `racebtc` puede leer después, sin ningún privilegio especial, el contenido que root acaba de verter ahí — que en realidad es el contenido de un archivo que el atacante **nunca podría haber leído por sí mismo**.

En resumen: el script confía en que la ruta verificada en el paso 1 (CHECK) sigue representando el mismo objeto en el paso 3 (USE), sin tener en cuenta que el **directorio completo** está bajo el control de un usuario no confiable, y que el sistema de archivos permite sustituir ese objeto (archivo → symlink) en cualquier momento dentro de la ventana de carrera.

### 10.3 ¿Por qué es, específicamente, una "race condition"?

Es una condición de carrera porque el resultado final (qué contenido termina en el log, y por extensión, si el atacante logra filtrar `/root/flag.txt`) **depende de qué operación gane la carrera contra el tiempo**:

- **Si el proceso root lee primero** (es decir, si el atacante tarda más de 3 segundos en sustituir el archivo por el symlink), el script simplemente leerá el contenido original e inofensivo del archivo, y el ataque falla.
- **Si el atacante sustituye el archivo por el symlink dentro de la ventana de 3 segundos**, cuando el script root llegue al paso 3 (USE), encontrará el symlink en lugar del archivo original, y leerá el contenido de `/root/flag.txt` sin saberlo.

No hay ningún mecanismo de bloqueo (*locking*), ninguna verificación criptográfica de integridad, ni una operación atómica (como abrir el archivo por **descriptor** en el paso 1 y seguir leyendo por ese mismo descriptor en el paso 3, en lugar de volver a resolver la ruta por nombre) que impida esta sustitución. El "ganador" de la carrera —el *script* de root leyendo el archivo original, o el atacante reemplazándolo a tiempo— determina el resultado, que es precisamente la definición de una condición de carrera explotable.

### 10.4 Diseño y ejecución del exploit (`privesc_exploit.sh`)

El propio laboratorio incluye un script ya preparado, `privesc_exploit.sh`, que automatiza la ventana de ataque descrita arriba. Se ejecuta directamente:

```bash
./privesc_exploit.sh
```

![Ejecución del exploit de escalada de privilegios](../images/Race/33-ejecucion-privesc-exploit-sh.png)

*Figura 33. Salida completa del exploit, mostrando cada fase del ataque TOCTOU en tiempo real.*

El exploit, a juzgar por su salida en pantalla, ejecuta exactamente esta secuencia de pasos, sincronizada con el comportamiento de `backup_script.sh`:

| Paso del exploit | Qué ocurre realmente | Por qué funciona |
|---|---|---|
| **`[1] Creando archivo inicial...`** | Se crea un archivo normal (por ejemplo, `~/backup_me/archivo`) con contenido inofensivo. | Este es el objeto que `backup_script.sh` detectará y pasará por su verificación inicial (`[ -e "$file" ]`), iniciando el conteo de los 3 segundos de espera. |
| **`[2] El script de backup lo detectará en 5 segundos...`** | El exploit espera, sin hacer nada, el intervalo necesario para que el bucle `for file in "$USER_DIR"/*` del script root recorra el directorio y encuentre el nuevo archivo (el script revisa el directorio cada 5 segundos, según el `sleep 5` final del bucle `while true`). | Hay que esperar a que comience exactamente el ciclo de detección del proceso root; si se sustituye el archivo demasiado pronto o demasiado tarde, se puede perder la ventana de carrera de ese ciclo. |
| **`[3] Ahora reemplazando el archivo por un symlink a /root/flag.txt...`** | El exploit **borra** el archivo original y crea en su lugar un **enlace simbólico con el mismo nombre**, apuntando a `/root/flag.txt` (equivalente a `rm archivo && ln -s /root/flag.txt archivo`). | Esta sustitución ocurre **durante** los 3 segundos de `sleep 3` del script root — es decir, **después** de que el CHECK (`[ -e "$file" ]`) ya se ejecutó con el archivo original, pero **antes** de que el USE (`cat "$file"`) se ejecute. El script root nunca vuelve a comprobar que el objeto sigue siendo "el mismo" archivo en un sentido estricto, solo que sigue existiendo algo en esa ruta (`[ -f "$file" ]`, que también es verdadero para un symlink que apunta a un archivo regular). |
| **`[4] Esperando a que el script root lea el symlink (max 10 segundos)...`** | El exploit espera (con un límite de seguridad de 10 segundos) a que el proceso root complete su paso de `cat "$file" >> "$LOG_FILE"`, lo que ahora significa leer `/root/flag.txt` con privilegios de root y volcar su contenido en `/tmp/backup_output.txt`. | Como `/tmp/backup_output.txt` tiene permisos `666` (lectura para todos), el exploit puede simplemente leer ese archivo desde la cuenta `racebtc` en cuanto el contenido aparezca, sin necesitar ningún privilegio adicional. |
| **`¡EXPLOIT EXITOSO!`** | El exploit localiza en `/tmp/backup_output.txt` el contenido que antes pertenecía exclusivamente a `/root/flag.txt`: **`FLAG{root_password:RaceCondition2024!}`**. | La flag contiene, en este laboratorio, directamente la contraseña de la cuenta `root`: **`RaceCondition2024!`**. |

En otras palabras: el exploit **no ataca directamente `/root/flag.txt`** (a lo cual `racebtc` nunca tendría permiso de acceso), sino que **engaña al proceso con privilegios de root** para que sea **él mismo** quien lea ese archivo y deposite voluntariamente su contenido en un lugar donde sí es legible por cualquier usuario (`/tmp/backup_output.txt`). El ataque funciona porque logra sincronizar la sustitución del archivo por el symlink exactamente dentro de la ventana de 3 segundos que separa el CHECK del USE — ni antes (el script aún no habría empezado a esperar), ni después (el script ya habría leído el contenido original e inofensivo).

### 10.5 Escalada final a root

Con la contraseña de root filtrada a través del ataque TOCTOU (`RaceCondition2024!`), se cambia de usuario:

```bash
su root
```

![Escalada de privilegios a root](../images/Race/34-escalada-privilegios-root.png)

*Figura 34. Tras ingresar la contraseña obtenida, `whoami` confirma acceso como **root**, completando por completo el laboratorio.*

---

## 11. Resultado

Se logró comprometer por completo la máquina objetivo siguiendo la siguiente cadena de ataque:

1. **Reconocimiento** con Nmap → SSH (22) y aplicación Flask/Werkzeug (5000).
2. **Nivel 1**: bypass del límite de "3 acciones mensuales" enviando 10 peticiones `POST /click` en paralelo con Burp Suite (*tab groups* + *send in parallel*), aprovechando que la verificación y el incremento del contador no son atómicos.
3. **Nivel 2**: duplicación del saldo en el Billing Portal enviando 10 peticiones `POST /level-2/redeem` en paralelo, canjeando un cupón de un solo uso (`TRIAL-10`) múltiples veces y acumulando $90.00, suficiente para comprar la suscripción PRO.
4. **Nivel 3**: compra de múltiples BTC en CoinTrade enviando 10 peticiones `POST /level-3/buy` en paralelo, todas validadas contra el mismo saldo inicial de $1,000 antes de que se descontara, obteniendo las credenciales SSH `racebtc` / `chocolate`.
5. **Acceso SSH** con las credenciales obtenidas.
6. **Enumeración** de un script (`backup_script.sh`) ejecutándose continuamente como root, documentado explícitamente como una demostración de **TOCTOU**.
7. **Análisis del script**: identificación de la ventana de 3 segundos entre la verificación de existencia del archivo (CHECK) y su lectura con `cat` (USE), sin revalidar que el objeto en esa ruta siga siendo el mismo.
8. **Explotación TOCTOU** con `privesc_exploit.sh`: sustitución de un archivo por un symlink a `/root/flag.txt` durante la ventana de carrera, logrando que el proceso root lea el archivo protegido y vuelque su contenido en un log con permisos `666`.
9. **Escalada de privilegios a root** mediante `su root`, usando la contraseña filtrada en la flag.

## 12. Conclusión

Esta práctica recorre el concepto de **condición de carrera** en tres capas distintas —límite de uso, saldo monetario y permisos de archivos del sistema operativo—, demostrando que el mismo defecto de diseño (verificar y actuar como si fueran una sola operación, sin que realmente lo sean) puede manifestarse tanto en la lógica de negocio de una aplicación web como en un script de administración de sistemas que corre con privilegios elevados. El caso de escalada de privilegios es particularmente ilustrativo del patrón **TOCTOU**: un proceso privilegiado nunca debe confiar en que una ruta de archivo sigue representando el mismo objeto entre el momento en que se verifica y el momento en que se usa, especialmente cuando el directorio contenedor es escribible por un usuario de menor privilegio. Como medidas de mitigación se recomienda:

- **A nivel de aplicación web:** implementar operaciones **atómicas** para verificar y actualizar contadores, saldos o estados de un solo uso — por ejemplo, mediante transacciones de base de datos con bloqueo (`SELECT ... FOR UPDATE`), operaciones atómicas de incremento/decremento a nivel de motor de datos, o bloqueos distribuidos (*locks*) por usuario/recurso durante toda la operación crítica.
- **Para cupones y promociones de un solo uso:** marcar el cupón como "usado" en la misma transacción atómica que valida y aplica su beneficio, no en un paso posterior y separado.
- **A nivel de sistema operativo:** evitar el patrón "verificar ruta → esperar → usar ruta" (TOCTOU). En su lugar, **abrir el archivo una sola vez** (obteniendo un descriptor de archivo) y realizar todas las operaciones posteriores (lectura, verificación de tipo, etc.) sobre ese **mismo descriptor**, nunca volviendo a resolver la ruta por nombre.
- **Usar `O_NOFOLLOW`** (o el equivalente en el lenguaje de scripting usado) al abrir archivos en directorios potencialmente controlados por usuarios no confiables, para que el sistema rechace seguir enlaces simbólicos.
- **No permitir que procesos con privilegios elevados procesen directorios escribibles por usuarios de bajo privilegio** sin las debidas validaciones; si es estrictamente necesario, dicho directorio debería estar aislado, con permisos restringidos (por ejemplo, `noexec`, `nosymfollow` si el sistema de archivos lo soporta) y ser propiedad del propio proceso privilegiado, no del usuario que deposita los archivos.
- **No usar `chmod 666` en archivos de log** que puedan contener información sensible volcada por un proceso con privilegios distintos a los del usuario que los lee; restringir los permisos de lectura solo a quienes realmente lo necesiten.
- **Aplicar límites de tasa (rate limiting)** y, si es posible, una verificación de **idempotencia** (identificadores únicos de solicitud) en *endpoints* críticos como canje de cupones o compras, de forma que peticiones duplicadas o concurrentes no se procesen más de una vez.

---

*Reporte elaborado como parte de la práctica "Race" (Medio).*
