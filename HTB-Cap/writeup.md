# Cap
*HackTheBox*: Machine Cap, Easy, Linux

https://app.hackthebox.com/machines/Cap

Guillermo Acquistapace, 16/12/2026

## Objetivo

Cap es una máquina Linux de dificultad fácil que expone un panel web de seguridad con capturas de tráfico. El objetivo es aprovechar un fallo de control de acceso para descargar la captura de otro usuario, obtener credenciales, entrar al sistema y escalar privilegios hasta root para leer las dos flags.

## Paso a paso

Arranqué con la máquina ya levantada en Hack The Box y la VPN conectada. La IP asignada era 10.129.238.249. Primero hice un ping de tres paquetes para confirmar que respondía.

![Imagen 1](1.png)

Con la máquina respondiendo, escaneé los mil puertos TCP más comunes. Usé `-Pn` para que Nmap no dependiera del descubrimiento por ping y asumiera que el host estaba arriba. Aparecieron tres puertos abiertos: 21, 22 y 80.

Después agregué detección de versiones con `-sV` y amplié el rango a los primeros 10000 puertos. Corrí `nmap -Pn 10.129.238.249` y después `sudo nmap -Pn -sV -p-10000 10.129.238.249`. El puerto 21 corría vsftpd 3.0.3, el 22 OpenSSH 8.2p1 Ubuntu y el 80 Gunicorn.

![Imagen 2](2.png)

El siguiente paso era ver qué ofrecía el puerto 80, así que abrí http://10.129.238.249 en el navegador. La página principal era un Security Dashboard.

![Imagen 3](3.png)

En el menú lateral había una opción llamada Security Snapshot que apuntaba a /capture. Era lo único que parecía generar y descargar archivos, así que la seguí.

![Imagen 4](4.png)

Al usarla, la aplicación generaba una captura de cinco segundos y me redirigía a /data/2. Esa captura aparecía con 0 paquetes en todas las métricas.

![Imagen 5](5.png)

En Burp vi que la descarga se pedía a /download/2 y que la respuesta venía con Content-Type application/vnd.tcpdump.pcap, filename=2.pcap y Content-Length 24. Habiendo abierto el archivo y buscado información, vi que un pcap vacío pesa justamente 24 bytes, que es solo la cabecera del formato.

![Imagen 6](6.png)

Como el identificador viajaba en la URL, probé cambiar el número en Repeater. Con /download/1 la respuesta también fue de 24 bytes, así que esa captura también estaba vacía. La aplicación parecía no comprobar de quién era cada captura, pero todavía no había encontrado una con tráfico.

![Imagen 7](7.png)

Entonces volví a probar los identificadores en /data desde Repeater. Con /data/0 la respuesta me mostró 72 paquetes, 69 de IP y 69 de TCP. Ese era el indicador de que había una captura con tráfico ajeno que podía pedir con el mismo identificador. Desde el navegador entré a /download/0 y descargué 0.pcap, que pesaba 9,7 KiB.

![Imagen 8](8.png)

Lo abrí con Wireshark. Al principio filtré por HTTP y quedaron solo 6 paquetes de 72. Eran un GET /, el pedido del CSS y un favicon que devolvía 404, así que no había nada interesante por ese lado.

![Imagen 9](9.png)

Para ver cómo se repartían los paquetes abrí Protocol Hierarchy dentro de Statistics. Ahí apareció FTP con 25 paquetes, el 34,7 %, mientras que HTTP eran solo 6. Ese era el tráfico que el filtro de HTTP estaba escondiendo.

![Imagen 10](10.png)

Filtré por FTP y vi la conversación contra vsFTPd 3.0.3. El cliente mandó `USER nathan`, el servidor respondió 331 pidiendo contraseña, después viajó `PASS Buck3tH4TF0RM3!` y la respuesta fue 230 Login successful. Más abajo se veían LIST y RETR notes.txt. Como FTP manda todo en texto plano la credencial queda legible en la captura.

![Imagen 11](11.png)

En el escaneo inicial había visto el puerto 22 abierto con OpenSSH. Probé las mismas credenciales por SSH con `ssh nathan@10.129.238.249`.

![Imagen 12](12.png)

Entré como nathan. El banner mostraba la distro Ubuntu 20.04.2 LTS con kernel 5.4.0-80-generic x86_64. Una vez adentro listé el directorio home y leí user.txt. La flag de usuario es a35ce7242c3e2864c1d4225dda5a594.

![Imagen 13](13.png)

Cuando retomé para hacer la escalada, la máquina se había cerrado. Al levantarla de nuevo en HTB la IP asignada cambió a 10.129.239.227. Volví a conectarme con nathan y seguí desde ese punto.

Con la sesión abierta volví a mirar mis permisos. `id` confirmó que era nathan, con UID 1001 y sin grupos adicionales. Probé `sudo -l` y la respuesta fue que nathan no podía ejecutar sudo en cap. En el fondo de la captura se ve la nueva IP asignada.

![Imagen 14](14.png)

Como no había nada por sudo, revisé las capabilities del sistema con `getcap -r / 2>/dev/null`. Aparecieron varias entradas. Las de ping, traceroute6 y mtr tenían cap_net_raw, que es lo esperable para herramientas de red. La que llamó la atención fue /usr/bin/python3.8 con cap_setuid,cap_net_bind_service+eip. Un intérprete de Python con cap_setuid es peligroso porque permite ejecutar código arbitrario con la capacidad de cambiar el UID del proceso a 0.

![Imagen 15](15.png)

Confirmé el binario con `getcap -v /usr/bin/python3.8` y volvió a mostrar la capability. En la captura se ve un intento previo con la ruta incompleta, donde me confundí utilizando tab y la terminal solo listó los archivos que empezaban con py. Cuando puse la ruta completa, ya se veía todo claramente.

La idea era que python3.8 ya arrancaba con cap_setuid, así que desde el propio código podía llamar a `os.setuid(0)` para pasar a root y después lanzar una shell.

```
/usr/bin/python3.8 -c 'import os; os.setuid(0); os.system("/bin/bash")'
```

Al ejecutarlo el prompt cambió a root.

![Imagen 16](16.png)

Ejecuté `id` para confirmar. El UID era 0(root), aunque el GID y los grupos seguían siendo 1001(nathan). Con UID 0 el proceso ya tenía privilegios de root. Como la shell había quedado en el home de nathan, subí dos directorios hasta la raíz, entré en /root y leí root.txt. La flag de root es 5f6b3034e415e536530d04b7dcf9a8a1.

![Imagen 17](17.png)

Con las dos flags leídas, salí de la shell de root, cerré la sesión de nathan y la conexión con 10.129.239.227 quedó cerrada.

![Imagen 18](18.png)

En este ejercicio se encadenaron dos problemas. Uno era que el panel web permitía pedir capturas de otros usuarios cambiando el identificador, y la máquina tenía una capability de más sobre Python. La primera exposición permitió obtener credenciales en texto plano desde un pcap y la segunda nos permitió pasar de nathan a root.

Y con eso la máquina quedó resuelta.
