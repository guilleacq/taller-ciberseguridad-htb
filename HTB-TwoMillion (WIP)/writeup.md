# TwoMillion
*HackTheBox*: Machine TwoMillion, Easy, Linux

https://app.hackthebox.com/machines/TwoMillion

Guillermo Acquistapace, 18/12/2026

## Objetivo

TwoMillion es una máquina Linux de dificultad fácil que expone una aplicación web con un sistema de invitaciones para registrarse. El objetivo es encontrar la forma de entrar a la aplicación, ganar acceso al sistema y escalar privilegios hasta root para leer las dos flags.

## Paso a paso

Arranqué con la máquina levantada en Hack The Box y la VPN conectada. La IP asignada era 10.129.241.187. Primero hice un ping de tres paquetes para confirmar que respondía.

![Imagen 1](1.png)

Con la conectividad confirmada tiré un nmap con detección de versiones sobre los puertos más comunes. Usé `nmap -Pn -sV 10.129.241.187` para que no dependiera del descubrimiento por ping. Aparecieron dos puertos abiertos, estaba el 22 con OpenSSH y el 80 con nginx.

![Imagen 2](2.png)

Por las dudas hice un escaneo de todos los puertos TCP con `nmap -p- --min-rate 5000 10.129.241.187` para verificar que no hubiera más servicios expuestos. Solo estaban el 22 y el 80.

![Imagen 3](3.png)

Con solo dos puertos abiertos, el punto de entrada tenía que ser la web. Abrí http://10.129.241.187 en el navegador y la página redirigió a http://2million.htb. El navegador de Burp mostró Unknown host: 2million.htb, porque ese dominio no se resolvía en la máquina.

![Imagen 4](4.png)

Para corregirlo agregué el dominio a /etc/hosts apuntando a la IP de la máquina. El navegador consulta ese archivo para resolver nombres, así que con ese cambio ya podía llegar al sitio.

```bash
echo "10.129.241.187 2million.htb" | sudo tee -a /etc/hosts
```

![Imagen 5](5.png)

Al recargar, el sitio cargó. Era una copia de la página de Hack The Box, con las secciones about, FAQ, join, commercial, labs, hall of fame y login.

![Imagen 6](6.png)

Entré a join, que me llevó a /invite, y probé con un código de invitación cualquiera.

![Imagen 7](7.png)

Al enviarlo, la página respondió con una alerta de código inválido.

![Imagen 8](8.png)

También probé el login con un email y una contraseña inventados.

![Imagen 9](9.png)

La respuesta fue User not found.

![Imagen 10](10.png)

Los formularios no me daban más información, así que fui a Burp para revisar las requests que se mandaban por atrás. En el historial HTTP encontré dos endpoints. El formulario de invitación hace un POST a /api/v1/invite/verify y el login hace un POST a /api/v1/user/login. Las respuestas vienen en JSON y la API parece estar toda bajo /api/v1.

![Imagen 11](11.png)

Ahí apareció el siguiente camino. El frontend estaba hablando con una API, así que los archivos JavaScript de la página probablemente tuvieran las demás rutas o la lógica que valida el código de invitación. Quería revisar el código de la página y de los scripts que carga. Desde el navegador se podía ver el código fuente, pero para extraer los scripts y buscar texto dentro me resultaba más cómodo la terminal. Por eso terminé bajando la página con curl y filtrando la salida con grep.

Primero listé los archivos JavaScript que carga la página de invitación.

```bash
curl -s http://2million.htb/invite | grep -o 'src="[^"]*"'
```

![Imagen 12](12.png)

Aparecieron dos scripts, estaba el /js/htb-frontend.min.js y /js/inviteapi.min.js. Probé bajar el primero, pero era el bundle general del frontend, un archivo enorme y muy comprimido en una sola línea que no aportaba nada a simple vista. Entonces fui directo al segundo, que por el nombre manejaba la lógica de las invitaciones.

```bash
curl -s http://2million.htb/js/inviteapi.min.js
```

![Imagen 13](13.png)

No me devolvió código legible. El script venía empaquetado dentro de una llamada a eval, con una función que reconstruye el código real a partir de una lista de palabras. Por lo que estuve investigando, es una forma común de compactar JavaScript, donde los nombres y fragmentos quedan reemplazados por tokens. Para entender qué hace hay que desempaquetarlo.

Busqué cómo desempaquetarlo y encontré una página llamada de4js. Le pasé el contenido del script y me mostró el código limpio.

![Imagen 14](14.png)

![Imagen 15](15.png)

Ahí se veían dos funciones. verifyInviteCode hace un POST a /api/v1/invite/verify, que era el mismo endpoint que había visto en Burp. makeInviteCode hace un POST a /api/v1/invite/how/to/generate. Esa segunda no estaba asociada a ningún botón de la página.

Probé llamar a makeInviteCode por API y la respuesta vino en ROT13. La decodifiqué y decía que, para generar el código de invitación, hiciera un POST a /api/v1/invite/generate. Llamé a ese endpoint, tomé el código que devolvió, lo pasé de base64 a texto plano y lo puse en la página /invite. La página lo aceptó y me llevó al formulario de registro.

Hasta ahí llegué por ahora. Queda pendiente seguir con el registro y el resto de la máquina.
