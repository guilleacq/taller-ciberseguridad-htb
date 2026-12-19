# Redeemer

## https://app.hackthebox.com/machines/Redeemer

A partir de un escaneo completo de puertos TCP con detección de versiones: `nmap -Pn -sV -p- --min-rate 5000 10.129.95.206` se identificó que el único puerto abierto era el 6379.

![Imagen 2](2.png)

Con el puerto identificado, se estableció una conexión al servicio Redis desde la terminal mediante `redis-cli -h 10.129.95.206`. La conexión fue establecida sin usuario ni contraseña.

![Imagen 3](3.png)

Con el comando `info` se obtuvo información sobre estado general del servidor. La sección Keyspace muestra db0:keys=4, indicando que la base cero tiene cuatro claves.

![Imagen 4](4.png)
![Imagen 5](5.png)

Con el comando `keys *` se listan todas las claves de la base actual y utilizando `get` es posible obtener el valor de una en particular. Al ejecutar `keys *` se obtienen cuatro claves: `numb`, `flag`, `temp` y `stor`.

![Imagen 6](6.png)

Al ejecutar el comando `get flag` se obtuvo la flag que permite resolver la máquina.

![Imagen 7](7.png)
