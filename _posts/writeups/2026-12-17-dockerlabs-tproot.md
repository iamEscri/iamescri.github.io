---
layout: writeup
title: "Tproot"
platform: dockerlabs
difficulty: very easy
os: linux
date: 2026-12-17
tags: [ftp, vsftpd, backdoor, cve-2011-2523, nmap]
description: "Acceso directo como root a través de una puerta trasera en vsftpd 2.3.4."
---

## Contexto

Tproot es una máquina bastante sencilla que tiene dos servicios expuestos, FTP y HTTP, pero el problema está en el servidor FTP. Tiene instalada una versión de vsftpd con una puerta trasera que permite conseguir una shell directamente como root. En esta máquina no hace falta buscar credenciales ni hacer una escalada de privilegios.

## Reconocimiento

Lo primero que hice fue comprobar si tenía conectividad con la máquina.

```bash
ping -c1 172.17.0.2
```

La máquina respondió con un TTL de 64, que suele ser el valor inicial en Linux. Esto ya me daba una pista del sistema operativo.

![Comprobación de conectividad con la máquina](/assets/img/writeups/dockerlabs/Tproot/dockerlabs-tproot-ping.png)

Una vez comprobado esto, hice un escaneo de todos los puertos TCP con Nmap.

```bash
nmap -sS -p- -n -T3 172.17.0.2 -oN nmap/01-puertos.txt
```

![Escaneo inicial de puertos TCP](/assets/img/writeups/dockerlabs/Tproot/dockerlabs-tproot-nmap.png)

Encontré dos puertos abiertos:

| Puerto | Servicio |
| --- | --- |
| 21/tcp | FTP |
| 80/tcp | HTTP |

Ahora que conocía los puertos abiertos, hice otro escaneo para identificar las versiones de ambos servicios y ejecutar los scripts por defecto de Nmap.

```bash
nmap -sV -sC -p80,21 172.17.0.2 -oN nmap/02-servicios.txt
```

![Versiones de los servicios FTP y HTTP](/assets/img/writeups/dockerlabs/Tproot/dockerlabs-tproot-servicios.png)

En el puerto 21 aparecía vsftpd 2.3.4 y en el puerto 80 Apache 2.4.58 sobre Ubuntu, mostrando la página por defecto de Apache.

La versión de vsftpd me llamó la atención porque está relacionada con una puerta trasera conocida, aunque todavía tenía que comprobar si la máquina era vulnerable.

## Enumeración

### FTP

Intenté acceder al FTP con el usuario `anonymous` para ver si podía listar archivos sin necesidad de tener credenciales, pero el servidor me pidió una contraseña y rechazó el acceso.

![Intento de acceso al servicio FTP](/assets/img/writeups/dockerlabs/Tproot/dockerlabs-tproot-ftp.png)

### Web

También quise comprobar el servicio web por si había algún directorio o archivo interesante detrás de la página por defecto. Para ello usé Gobuster.

```bash
gobuster dir -u http://172.17.0.2/ -w /usr/share/wordlists/dirb/common.txt -x php,txt,html -o gobuster_80.txt
```

Usé un diccionario común y añadí las extensiones PHP, TXT y HTML para buscar también archivos y no solo rutas de directorios.

![Resultado de la enumeración web con Gobuster](/assets/img/writeups/dockerlabs/Tproot/dockerlabs-tproot-gobuster.png)

El resultado más útil fue el `index.html`, que devolvía un 200 y correspondía a la página por defecto. También aparecieron varias rutas con un 403, como `server-status`. No encontré nada accesible que me sirviera para avanzar con la web, así que volví a centrarme en el FTP.

## Explotación

La vulnerabilidad que me interesaba comprobar es la [CVE-2011-2523](https://nvd.nist.gov/vuln/detail/CVE-2011-2523). Lo curioso de este caso es que no fue simplemente un fallo de programación de vsftpd. Entre finales de junio y principios de julio de 2011 se distribuyó una copia modificada de la versión 2.3.4 que llevaba una puerta trasera. Por eso no todas las instalaciones de esa versión tenían por qué estar afectadas.

Para comprobarlo en esta máquina utilicé el script de Nmap dedicado a detectar esa puerta trasera. El resultado fue positivo y, además, el propio script consiguió ejecutar el comando `id`.

<!-- CAPTURA EXISTENTE: recortar la captura de la página 4 para que se vean el estado VULNERABLE, la CVE y el resultado de id. -->
![Confirmación de la vulnerabilidad y ejecución del comando id](/assets/img/writeups/dockerlabs/Tproot/dockerlabs-tproot-vulnerabilidad.png)

La salida devolvió `uid=0(root) gid=0(root) groups=0(root)`. Con esto ya tenía confirmado que la máquina era vulnerable y que la puerta trasera permitía ejecutar comandos con privilegios de root.

Una vez confirmada la vulnerabilidad, quise explotarla manualmente. Esta puerta trasera funciona de una forma bastante curiosa, ya que el código malicioso está programado para detectar una carita feliz en el nombre de usuario al intentar autenticarse en el FTP. Cuando detecta este patrón, activa la puerta trasera y abre una shell con privilegios de root en el puerto 6200/TCP.

Por eso me conecté al FTP e introduje un nombre de usuario terminado en una carita feliz, como se ve en la siguiente captura.

![Activación de la puerta trasera de vsftpd mediante el nombre de usuario](/assets/img/writeups/dockerlabs/Tproot/dockerlabs-tproot-backdoor.png)

Después hice otro escaneo con Nmap y, como podemos ver, ahora aparecía abierto el puerto 6200, que anteriormente estaba cerrado.

![Puerto adicional abierto tras comprobar la puerta trasera](/assets/img/writeups/dockerlabs/Tproot/dockerlabs-tproot-puerto-6200.png)

Por último, me conecté con Netcat (nc) a la shell que se había abierto. No tuve que iniciar sesión con ninguna credencial válida. Una vez dentro, ejecuté `whoami` y me devolvió `root`.

<!-- CAPTURA EXISTENTE: recortar la captura final de la página 5 para conservar la salida de whoami. -->
![Comprobación del usuario root en la shell](/assets/img/writeups/dockerlabs/Tproot/dockerlabs-tproot-root.png)

El acceso ya era como root desde el principio, así que no tuve que hacer una escalada de privilegios.

## Reflexión

Lo que me llevo de esta máquina es que tener actualizado un servicio es importante, pero también lo es saber de dónde viene el software que estamos instalando. En este caso el problema estaba en una descarga modificada del servidor FTP. Si el mismo fallo estuviera presente en un servidor real, alguien podría llegar a tener control total del sistema sin conocer una contraseña válida.

Para evitar algo así descargaría los paquetes desde repositorios de confianza, comprobaría sus firmas cuando estén disponibles y mantendría un inventario de los servicios y versiones que tengo instalados para poder revisar qué CVEs les afectan.

A nivel defensivo también me parece interesante el cambio en los puertos abiertos. Si un servidor FTP empieza a escuchar inesperadamente en un puerto nuevo, merece la pena revisar qué proceso lo ha abierto y qué conexiones está recibiendo. Restringir los puertos expuestos con un firewall ayuda a reducir el riesgo, pero si el software instalado lleva una puerta trasera, hay que sustituirlo por una copia fiable e investigar el posible compromiso del servidor.
