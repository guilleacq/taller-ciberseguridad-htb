# Redeemer
*HackTheBox*: Machine Redeemer, Very Easy, Linux

https://app.hackthebox.com/machines/Redeemer

Guillermo Acquistapace, 18/12/2026

## Objetivo

Redeemer es una máquina Linux de dificultad muy fácil que expone un servicio Redis sin autenticación. El objetivo es enumerar los puertos abiertos, conectarse al servidor y revisar las claves guardadas para encontrar la flag.

## Paso a paso

Arranqué con la máquina levantada en Hack The Box y la VPN conectada. La IP asignada era 10.129.95.206. Primero hice un ping de tres paquetes para confirmar que respondía.

![Imagen 1](1.png)

Las respuestas llegaban con TTL 63, así que la máquina era Linux. Con la conectividad confirmada tiré un escaneo completo de puertos TCP con detección de versiones: `nmap -Pn -sV -p- --min-rate 5000 10.129.95.206`. La primera vez escribí mal el comando, con nmp en lugar de nmap, y la terminal me ofreció instalar npm. Lo corregí y volví a ejecutarlo. El único puerto abierto era el 6379, con Redis key-value store 5.0.7.

![Imagen 2](2.png)

Con el puerto identificado, me conecté al servicio Redis desde la terminal con `redis-cli -h 10.129.95.206`. El cliente entró directo al prompt sin pedirme usuario ni contraseña.

![Imagen 3](3.png)

Ya dentro de Redis quise ver qué estaba corriendo y si había datos. Busqué cómo se enumeraba el servicio con redis-cli y vi que el comando `info` devuelve el estado general del servidor. Lo ejecuté y en la salida aparecía la versión 5.0.7, que corría sobre Linux 5.4.0-77-generic, y la ruta del archivo de configuración /etc/redis/redis.conf.

![Imagen 4](4.png)

Al final de la misma salida, la sección Keyspace mostraba db0:keys=4. Eso me decía que la base cero tenía cuatro claves para revisar.

![Imagen 5](5.png)

Como Redis ya me había respondido sin autenticación, investigué los comandos básicos para listar y leer las claves. Vi que `keys *` muestra todas las claves de la base actual y que `get` devuelve el valor de una en particular. Al ejecutar `keys *` aparecieron cuatro: numb, flag, temp y stor.

![Imagen 6](6.png)

Por el nombre fui directo a la clave flag. Ejecuté `get flag` y el servidor devolvió el valor. La flag de Redeemer es 03e1d2b376c37ab3f5319922053953eb.

![Imagen 7](7.png)
