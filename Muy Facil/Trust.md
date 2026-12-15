# Reporte de Práctica — Trust

**Plataforma:** TheHackersLabs (DockerLabs)
**Dificultad:** Muy Fácil
**Autor del laboratorio:** El Pingüino de Mario
**Categoría:** Fuerza bruta / Enumeración web y SSH
**Herramientas utilizadas:** Nmap, SecLists, Hydra, Gobuster

---

## 1. Objetivo

Para esta práctica se utiliza el laboratorio llamado **Trust**, centrado en el uso de herramientas de **fuerza bruta**. El objetivo es identificar credenciales válidas de un servicio SSH expuesto y obtener acceso a la máquina objetivo como usuario del sistema.

![Ficha del laboratorio Trust](../images/Trust/trust_ficha_laboratorio.png)

*Figura 1. Ficha de la práctica "Trust" en la plataforma, clasificada con dificultad **Muy Fácil** y publicada por El Pingüino de Mario.*

---

## 2. Despliegue del laboratorio

Se despliega la máquina vulnerable mediante el script de despliegue automático proporcionado por la plataforma:

```bash
sudo bash auto_deploy.sh trust.tar
```

![Despliegue del contenedor Trust](../images/Trust/trust_despliegue_contenedor.png)

*Figura 2. Despliegue del contenedor Docker correspondiente al laboratorio. Al finalizar, se obtiene la dirección IP asignada a la máquina objetivo: **172.17.0.2**.*

---

## 3. Reconocimiento (Escaneo de puertos)

Se realiza un escaneo completo de puertos con Nmap, incluyendo detección de versiones y scripts por defecto:

```bash
sudo nmap -p- -sS -sC -sV -T5 -n -Pn -vvv 172.17.0.2
```

**Desglose del comando:**

| Parámetro | Función |
|---|---|
| `sudo` | Ejecuta Nmap como root, necesario para el escaneo SYN sin conexión completa. |
| `-p-` | Escanea los 65,535 puertos TCP posibles, en lugar de solo los 1,000 más comunes. |
| `-sS` | *TCP SYN scan*: detecta puertos abiertos sin completar el *handshake* de tres vías. |
| `-sC` | Ejecuta el conjunto predeterminado de scripts NSE para obtener información adicional. |
| `-sV` | Identifica la versión del servicio y del software en cada puerto abierto. |
| `-T5` | Plantilla de velocidad más agresiva, a costa de mayor probabilidad de perder paquetes. |
| `-n` | Desactiva la resolución inversa de DNS, ahorrando tiempo. |
| `-Pn` | Omite el descubrimiento previo (ping), útil si el objetivo bloquea ICMP/ARP. |
| `-vvv` | Máximo nivel de verbosidad para seguir el progreso en tiempo real. |

![Resultado del escaneo de puertos](../images/Trust/trust_escaneo_nmap_puertos.png)

*Figura 3. Resultado del escaneo: se identifican dos puertos abiertos — **22/tcp (SSH, OpenSSH 9.2p1 Debian)** y **80/tcp (HTTP, servidor PHP sobre Apache2, página por defecto de Debian)**.*

Con dos servicios expuestos, se decide enfocar el ataque en el servicio **SSH**, ya que suele ser más directo de comprometer mediante fuerza bruta si se cuenta con credenciales débiles.

---

## 4. Enumeración de usuarios y fuerza bruta inicial (SSH)

Para intentar un ataque de fuerza bruta contra SSH, primero se necesitan nombres de usuario candidatos. Se instala **SecLists**, una colección de diccionarios ampliamente utilizada en pruebas de intrusión:

```bash
sudo apt update && sudo apt install -y seclists
```

Adicionalmente, se mantiene actualizada la base de datos de `locate` para facilitar la localización de wordlists en el sistema:

```bash
sudo apt install -y plocate && sudo updatedb
```

Con los diccionarios disponibles, se lanza un primer ataque de fuerza bruta combinando una lista de nombres comunes con el diccionario de contraseñas `rockyou.txt`:

```bash
hydra -L /usr/share/seclists/Usernames/Names/names.txt -P /usr/share/wordlists/rockyou.txt -t 16 -I ssh://172.17.0.2
```

**Desglose del comando:**

- **`hydra`**: herramienta de auditoría y fuerza bruta para probar autenticación en servicios de red.
- **`-L /usr/share/seclists/Usernames/Names/names.txt`**: lista de nombres de usuario a probar (`-L` = *login list*). Al usar `names.txt` se prueban muchos nombres propios y de cuentas, lo que alarga considerablemente el ataque.
- **`-P /usr/share/wordlists/rockyou.txt`**: lista de contraseñas (`-P` = *password list*).
- **`ssh://172.17.0.2`**: protocolo y dirección IP objetivo; si no se especifica puerto, Hydra asume el 22 por defecto.
- **`-t 16`**: número de tareas/hilos concurrentes, acelerando el ataque a costa de mayor carga sobre el servicio.
- **`-I`**: ignora un archivo de restauración previo e inicia el ataque desde cero.

> **Nota sobre el puerto:** si el servicio SSH escuchara en un puerto distinto (por ejemplo 2222 o 2200), debe añadirse `-s <PUERTO>` antes del objetivo, o bien usar la sintaxis `ssh://172.17.0.2:2222`.

![Inicio del ataque de fuerza bruta con Hydra](../images/Trust/trust_hydra_fuerza_bruta_usuarios.png)

*Figura 4. Lanzamiento del ataque de fuerza bruta combinando la lista de nombres comunes con `rockyou.txt`. Este ataque fue considerablemente lento (más de 4 horas de ejecución) debido al tamaño combinado de ambos diccionarios.*

![Credenciales válidas encontradas](../images/Trust/trust_hydra_credenciales_encontradas.png)

*Figura 5. Tras varias horas de ejecución, Hydra reporta una combinación válida: usuario **mario**, contraseña **chocolate**.*

---

## 5. Vía alterna: enumeración web con Gobuster

En paralelo a la fuerza bruta por diccionario, se explora una segunda vía más eficiente: enumerar el servicio web (puerto 80) en busca de rutas o archivos ocultos que revelen información útil, como nombres de usuario válidos.

```bash
gobuster dir -u http://172.17.0.2 -w /usr/share/wordlists/dirb/common.txt -x html,php,txt,js,bak -t 30 --exclude-length 10701
```

**Desglose del comando:**

- **`gobuster dir`**: busca directorios y archivos en un servidor web.
- **`-u http://172.17.0.2`**: URL base del objetivo.
- **`-w /usr/share/wordlists/dirb/common.txt`**: diccionario de rutas/nombres a probar.
- **`-x html,php,txt,js,bak`**: añade estas extensiones a cada palabra del diccionario para también buscar archivos.
- **`-t 30`**: ejecuta el escaneo con 30 hilos simultáneos.
- **`--exclude-length 10701`**: oculta las respuestas cuya longitud sea exactamente 10701 bytes, filtrando así los falsos positivos de la página por defecto de Apache/Debian.

![Enumeración de directorios con Gobuster](../images/Trust/trust_gobuster_enumeracion_web.png)

*Figura 6. Gobuster identifica el archivo **`secret.php`** (HTTP 200, 927 bytes) entre las rutas comunes del servidor web.*

Al acceder a dicho archivo, la página hace una alegoría directa al nombre **"Mario"**, confirmando la existencia de un usuario con ese nombre en el sistema:

![Pista del usuario en secret.php](../images/Trust/trust_secret_php_pista_usuario.png)

*Figura 7. El archivo `secret.php` saluda explícitamente con el mensaje "Hola Mario,", confirmando de forma independiente el nombre de usuario ya obtenido por fuerza bruta.*

---

## 6. Ataque dirigido y confirmación de credenciales

Con el nombre de usuario confirmado por dos vías distintas (fuerza bruta por diccionario y enumeración web), se repite el ataque de Hydra, esta vez dirigido únicamente al usuario **mario**, lo que reduce drásticamente el tiempo de ejecución frente al primer intento:

```bash
hydra -l mario -P /usr/share/wordlists/rockyou.txt -t 16 -I ssh://172.17.0.2
```

![Confirmación de credenciales para el usuario mario](../images/Trust/trust_hydra_confirmacion_mario.png)

*Figura 8. Ataque dirigido contra el usuario `mario`, que confirma en segundos la contraseña **chocolate**, validando el hallazgo anterior.*

---

## 7. Acceso inicial por SSH

Con las credenciales válidas (`mario` / `chocolate`), se inicia sesión directamente por SSH contra la máquina objetivo:

```bash
ssh mario@172.17.0.2
```

![Inicio de sesión SSH con el usuario mario](../images/Trust/trust_ssh_login_inicial.png)

*Figura 9. Primer inicio de sesión SSH como `mario`, aceptando la huella (*fingerprint*) del host y autenticando con la contraseña obtenida. El acceso es exitoso sobre un Kali Linux 7.1.5 (contenedor `bf277d7c0417`).*

---

## 8. Escalada de privilegios

Una vez dentro del sistema como el usuario `mario`, se revisan los permisos de `sudo` asignados a la cuenta mediante:

```bash
sudo -l
```

![Permisos sudo del usuario mario](../images/Trust/trust_sudo_l_permisos_vim.png)

*Figura 10. La salida de `sudo -l` muestra que el usuario `mario` puede ejecutar **`/usr/bin/vim` como cualquier usuario (ALL)** sin restricciones adicionales.*

El binario `vim` es un ejecutable conocido y catalogado en [GTFOBins](https://gtfobins.github.io/gtfobins/vim/) como vector de escalada de privilegios cuando se permite su ejecución vía `sudo`: al tener control total sobre el editor, es posible invocar su comando interno `:!` para lanzar una shell del sistema heredando los privilegios de `root` con los que se ejecuta `vim`.

Aprovechando este permiso, se ejecuta:

```bash
sudo vim -c ':!/bin/bash'
```

Este comando le indica a `vim` que, nada más iniciar, ejecute el comando de shell (`:!`) `/bin/bash`, abriendo una shell interactiva que hereda los privilegios con los que corre `vim` (root, por efecto de `sudo`).

![Escalada de privilegios a root mediante vim](../images/Trust/trust_escalada_privilegios_root.png)

*Figura 11. Tras ejecutar el comando, se obtiene una shell interactiva como **root**, confirmada con `whoami`, completando así la escalada de privilegios sobre la máquina.*

---

## 9. Resultado

Se logró comprometer por completo la máquina objetivo siguiendo la cadena de ataque:

1. **Credenciales SSH válidas** obtenidas por fuerza bruta y confirmadas por enumeración web: usuario `mario`, contraseña `chocolate`.
2. **Acceso inicial** al sistema como usuario `mario` vía SSH.
3. **Escalada de privilegios a root** aprovechando un permiso `sudo` mal configurado sobre el binario `vim`.

## 10. Conclusión

Esta práctica muestra cómo la combinación de **fuerza bruta** y **enumeración web** puede acelerar significativamente la obtención de credenciales válidas: mientras un ataque de diccionario "a ciegas" (usuario + contraseña desconocidos) puede tardar horas, identificar primero el nombre de usuario mediante enumeración web (Gobuster) reduce el problema a un solo diccionario de contraseñas, agilizando el ataque de minutos a segundos. Asimismo, la fase de escalada de privilegios evidencia un riesgo muy común en entornos reales: otorgar permisos de `sudo` sobre editores de texto u otras herramientas con funcionalidades de ejecución de comandos, sin restringir sus capacidades. Como medidas de mitigación se recomienda:

- Deshabilitar la autenticación por contraseña en SSH y utilizar exclusivamente autenticación por llave pública.
- Implementar políticas de bloqueo de cuenta tras intentos fallidos (p. ej. `fail2ban`).
- Evitar exponer información sensible (nombres de usuario, pistas) en páginas web accesibles públicamente.
- Forzar contraseñas robustas y únicas, evitando valores presentes en diccionarios comunes como `rockyou.txt`.
- Nunca otorgar permisos de `sudo` sobre binarios que permitan escapar a una shell (editores, paginadores, intérpretes), o en su defecto usar `rbash`/restricciones adicionales y revisar listas como [GTFOBins](https://gtfobins.github.io/) al definir políticas de `sudoers`.

---

*Reporte elaborado como parte de la práctica "Trust" (Muy Fácil).*
