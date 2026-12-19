# Cap

## https://app.hackthebox.com/machines/Cap

Primero, se realizó un escaneo con `nmap` sobre los mil puertos TCP más comunes. Aparecieron tres puertos abiertos: 21, 22 y 80.

![Imagen 2](2.png)

En la interfaz web se observa un *dashboard*.

![Imagen 3](3.png)

En el menú lateral se observa una opción llamada "Security Snapshot" que apunta a `/capture`.

![Imagen 4](4.png)

Al invocarla, la aplicación genera una redirección a `/data/2`. Esa captura aparece con 0 paquetes en todas las métricas.

![Imagen 5](5.png)

La descarga se realiza desde el componente `/download/2` y se obtiene un archivo `.pcap`, en este caso sin datos relevantes.

![Imagen 6](6.png)

Como el identificador viajaba en la URL, probé cambiar el número en Repeater. Con /download/1 la respuesta también fue de 24 bytes, así que esa captura también estaba vacía. La aplicación parecía no comprobar de quién era cada captura, pero todavía no había encontrado una con tráfico.

![Imagen 7](7.png)

Modificando la ruta para obtener `/data/0` se observan valores distintos, indicando el acceso a una captura de otro usuario. Al descargar la captura se obtiene el archivo `0.pcap`.

![Imagen 8](8.png)

Al abrir el archivo con WireShark y observar el Protocol Hierarchy dentro de Statistics, se identificaron varios paquetes FTP.

![Imagen 10](10.png)

Aplicando un filtro por protocolo FTP se observan las siguientes credenciales: `nathan:Buck3tH4TF0RM3`.

![Imagen 11](11.png)

Fue posible realizar un inicio de sesión exitoso mediante `ssh` para el usuario `nathan` utilizando las credenciales obtenidas y obtener la *flag* del usuario.

![Imagen 13](13.png)

Revisando las capabilities del sistema con `getcap -r / 2>/dev/null` aparecieron varias entradas. Particularmente: `/usr/bin/python3.8` con `cap_setuid,cap_net_bind_service+eip` resulta interesante dado que permite ejecutar código Python arbitrario con la capacidad de cambiar el UID del proceso a 0 (root).

![Imagen 15](15.png)

Al ejecutar el siguiente comando se utiliza el binario de Python que permite esstablecer el UID=0 y ejecutar una terminal con privilegios de `root`.

```
/usr/bin/python3.8 -c 'import os; os.setuid(0); os.system("/bin/bash")'
```

![Imagen 16](16.png)

De esta forma fue posible elevar privilegios en la máquina y leer la segunda *flag*.

![Imagen 17](17.png)
