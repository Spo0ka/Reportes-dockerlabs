# Reporte de Práctica — FirstHacking

**Plataforma:** TheHackersLabs
**Dificultad:** Muy Fácil
**Autor del laboratorio:** El Pingüino de Mario
**Herramientas utilizadas:** Nmap, Python3 (venv), pwntools, nclib

---

## 1. Objetivo

Identificar y explotar una vulnerabilidad en los servicios expuestos de la máquina objetivo `FirstHacking`, con el fin de obtener acceso como usuario con privilegios de **root**.

![Portal de la práctica FirstHacking](../images/FirstHacking/01_portal_firsthacking.png)

*Figura 1. Ficha de la práctica "FirstHacking" en la plataforma, clasificada con dificultad **Muy Fácil** y publicada por El Pingüino de Mario. Este es el punto de partida del ejercicio.*

---

## 2. Despliegue del laboratorio

Se despliega la máquina vulnerable mediante el script de despliegue automático proporcionado por la plataforma:

```bash
sudo bash auto_deploy.sh firsthacking.tar
```

![Despliegue del laboratorio](../images/FirstHacking/02_despliegue_laboratorio.png)

*Figura 2. Ejecución del script `auto_deploy.sh`, el cual descarga y levanta el contenedor Docker de la máquina vulnerable. Al finalizar, el script informa la dirección IP asignada: **172.17.0.2**.*

---

## 3. Reconocimiento (Escaneo de puertos)

Con la máquina ya desplegada, se ejecuta un escaneo completo de puertos con Nmap, incluyendo detección de versiones y scripts por defecto, forzando la resolución sin ping (`-Pn`) y sin resolución DNS (`-n`) para agilizar el escaneo:

```bash
sudo nmap -p- -sS -sC -sV -T5 -n -Pn -vvv 172.17.0.2
```

![Comando de escaneo Nmap](../images/FirstHacking/03_comando_nmap_escaneo.png)

*Figura 3. Lanzamiento del escaneo agresivo de Nmap contra la totalidad de los 65535 puertos de la máquina objetivo.*

![Resultado del escaneo de puertos](../images/FirstHacking/04_resultado_escaneo_puertos.png)

*Figura 4. Resultado del escaneo: de todo el rango de puertos, únicamente el puerto **21/tcp (FTP)** se encuentra abierto, corriendo el servicio **vsftpd 2.3.4** sobre un sistema operativo Unix.*

Del escaneo se concluye que la superficie de ataque se reduce a un único servicio expuesto: FTP.

---

## 4. Enumeración de vulnerabilidades

Dado que solo existe un puerto disponible, se enfoca el análisis sobre el mismo utilizando los scripts de detección de vulnerabilidades de Nmap:

```bash
sudo nmap -p21 --script=vuln 172.17.0.2
```

![Detección de vulnerabilidad vsFTPd backdoor](../images/FirstHacking/05_nmap_vuln_cve.png)

*Figura 5. El script `ftp-vsftpd-backdoor` de Nmap identifica que la versión **vsFTPd 2.3.4** está comprometida por una puerta trasera conocida, catalogada como **CVE-2011-2523** (BID:48539), marcada como **VULNERABLE (Exploitable)** y con evidencia de ejecución remota de comandos (`id` → `uid=0(root)`).*

El servicio **vsFTPd 2.3.4** presenta una puerta trasera (backdoor) conocida que permite obtener una shell con privilegios de **root** de forma directa, sin necesidad de autenticación.

---

## 5. Explotación

Para explotar la vulnerabilidad se utiliza el exploit público desarrollado por **Maalfer**, disponible en el repositorio [CVE-2011-2523-vsftpd-2.3.4-exploit](https://github.com/Maalfer/CVE-2011-2523-vsftpd-2.3.4-exploit).

![Repositorio del exploit en GitHub](../images/FirstHacking/06_repositorio_exploit_github.png)

*Figura 6. Repositorio público del exploit, que incluye el script `exploit.py` y su documentación (`README.md`) con las instrucciones de preparación del entorno.*

### 5.1 Clonación del repositorio

```bash
git clone https://github.com/Maalfer/CVE-2011-2523-vsftpd-2.3.4-exploit.git
cd CVE-2011-2523-vsftpd-2.3.4-exploit
ls
```

![Clonación del repositorio del exploit](../images/FirstHacking/07_git_clone_exploit.png)

*Figura 7. Clonación exitosa del repositorio del exploit mediante `git clone`.*

![Estructura de la carpeta del exploit](../images/FirstHacking/08_estructura_carpeta_exploit.png)

*Figura 8. Verificación del contenido descargado: `exploit.py` (script del exploit) y `README.md` (documentación de uso), dentro del directorio de trabajo.*

### 5.2 Preparación del entorno

Se crea un entorno virtual de Python para instalar las dependencias sin afectar al sistema global de Kali:

```bash
python3 -m venv venv
ls
source venv/bin/activate
```

![Creación y activación del entorno virtual](../images/FirstHacking/09_entorno_virtual_venv.png)

*Figura 9. Creación del entorno virtual `venv`, verificación de su creación y activación del mismo. El prefijo `(venv)` en el prompt confirma que `python`/`pip` ahora apuntan a este entorno aislado.*

### 5.3 Instalación de dependencias

Se instalan las librerías requeridas por el exploit: **pwntools** (framework de explotación) y **nclib** (librería para manejo de conexiones de red tipo netcat).

```bash
pip install pwn
```

![Instalación de pwntools](../images/FirstHacking/10_instalacion_pwntools.png)

*Figura 10. Instalación de la librería `pwn` (pwntools) dentro del entorno virtual activo.*

```bash
pip install nclib
```

![Instalación de nclib](../images/FirstHacking/11_instalacion_nclib.png)

*Figura 11. Instalación de la librería `nclib`, instalada exitosamente (`Successfully installed nclib-1.0.8`). Con esto el entorno queda completamente preparado para ejecutar el exploit.*

### 5.4 Ejecución del exploit

Con el entorno listo, se ejecuta el exploit indicando la IP de la máquina objetivo:

```bash
python3 exploit.py 172.17.0.2
```

![Ejecución del exploit y obtención de shell root](../images/FirstHacking/12_ejecucion_exploit_shell_root.png)

*Figura 12. El exploit se conecta al puerto 21, detecta el servidor vsftpd, dispara la puerta trasera y se conecta automáticamente al puerto **6200**, obteniendo una shell interactiva. La verificación con `whoami` confirma acceso como usuario **root**.*

---

## 6. Resultado

Se logró obtener una shell interactiva con privilegios de **root** aprovechando la puerta trasera del servicio vsftpd 2.3.4, sin necesidad de autenticación ni movimiento lateral adicional.

## 7. Conclusión

Esta práctica evidencia el riesgo de mantener versiones de software obsoletas y comprometidas expuestas en producción. La vulnerabilidad **CVE-2011-2523** es un ejemplo clásico de puerta trasera introducida en un paquete de software distribuido públicamente, cuya explotación es trivial y otorga acceso total al sistema. Como medida de mitigación se recomienda:

- Actualizar vsftpd a una versión reciente y verificada.
- Verificar la integridad de los binarios descargados (checksums/firmas).
- Restringir el acceso a servicios FTP mediante firewall y segmentación de red.
- Monitorear el tráfico en puertos no estándar como el 6200 utilizado por el backdoor.

---

*Reporte elaborado como parte de la práctica "FirstHacking" (Muy Fácil).*
