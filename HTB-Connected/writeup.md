# Connected

## https://app.hackthebox.com/machines/Connected

Al acceder a la página se observa la versión de freePBX utilizada

![Screenshot 2026-12-15 at 18.16.30.png](connected/Screenshot_2026-12-15_at_18.16.30.png)

La versión en uso es vulnerable a CVE-2025-57819, que tiene varios exploits públicos

Al correr el eploit se observa que se pueden ejecutar comandos en el parámetro de la URL

https://github.com/watchtowrlabs/watchTowr-vs-FreePBX-CVE-2025-57819/tree/main

![Screenshot 2026-12-15 at 18.51.39.png](connected/Screenshot_2026-12-15_at_18.51.39.png)

Al enviar un payload de shell reversa desde el parámetro `cmd` de la URL, teniendo un puerto de escucha abierto, se obtiene la shell y la flag del usuario.

![Screenshot 2026-12-16 at 18.51.47.png](connected/Screenshot_2026-12-16_at_18.51.47.png)

![Screenshot 2026-12-15 at 19.00.07.png](connected/Screenshot_2026-12-15_at_19.00.07.png)

Al listar los procesos en ejecución (`ps aux`) se observa el proceso `incrond` (ejecuta procesos a partir de que sucede un evento).

![Screenshot 2026-12-16 at 18.48.12.png](connected/Screenshot_2026-12-16_at_18.48.12.png)

Al ver los archivos en el directorio `/etc/incron.d` se observan los archivos vigilados por `incron`. Estos registros indican que si se modifica el primer archivo listado, se ejecuta el segundo.

![Screenshot 2026-12-16 at 19.02.06.png](connected/Screenshot_2026-12-16_at_19.02.06.png)

Particularmente se observa que el archivo `/usr/sbin/sysadmin_dahdi_restart` le pertenece a root por lo que ejecuta con sus permisos.

![Screenshot 2026-12-17 at 22.18.31.png](connected/Screenshot_2026-12-17_at_22.18.31.png)

Al analizar el contenido del archivo /usr/sbin/sysadmin_dahdi_restart (que al ser modificado ejecuta `/usr/sbin/sysadmin_dahdi_restart`), se observa que invoca al archivo `/etc/init.d/dahdi`.

![Screenshot 2026-12-17 at 22.18.19.png](connected/Screenshot_2026-12-17_at_22.18.19.png)

Se observa que la configuración de ese archivo se obtiene a partir de la invocación al archivo `/etc/dahdi/init.conf`.

![Screenshot 2026-12-17 at 22.20.17.png](connected/Screenshot_2026-12-17_at_22.20.17.png)

El archivo `/etc/dahdi/init.conf` le pertenece al usuario actual y puede ser escrito por él.

![Screenshot 2026-12-17 at 22.20.48.png](connected/Screenshot_2026-12-17_at_22.20.48.png)

Al plantar un payload de shell reversa en el archivo de configuración y modificar el archivo `/var/spool/asterisk/sysadmin/dahdi_restart` se realiza el trigger de la operación que ejecuta el payload como root.

![Screenshot 2026-12-17 at 22.38.49.png](connected/Screenshot_2026-12-17_at_22.38.49.png)

Al levantar un puerto de escucha con netcat antes de ejecutar el payload se recibe la shell, obteniendo permisos de root y la flag.

![Screenshot 2026-12-17 at 22.39.21.png](connected/Screenshot_2026-12-17_at_22.39.21.png)