# Redes WiFi

## Redes Abiertas
Las redes abiertas son redes que no tienen un cifrado es decir que no tiene clave, esto con la intención de dar un servicio a muchas personas en espacios abiertos y lugares específicos como oficinas o cafés.
Los métodos de protección más comunes son:

### Bloqueo de MAC
Uno de los métodos de protección más comunes en las redes abiertas y en algunas cerradas es el bloqueo de las direcciones físicas (MAC), de este modo solo los dispositivos con las direcciones aceptadas dentro de las [listas blancas](https://github.com/SemilleroSeguridadInformatica/Sem-Security/wiki/Hacking-WiFi#conceptos) de los AP, routers o diferentes dispositivos red. 
La forma de saltarse esta seguridad es simplemente hacer un [spoofing de MAC](https://github.com/SemilleroSeguridadInformatica/Sem-Security/wiki/Hacking-WiFi#conceptos) con una de las aceptadas dentro de las listas.

### Contabilización de tiempo
Uno de los métodos comunes para limitar el acceso a una red WiFi abierta es contabilizar el tiempo de conexión; lo que se hace es contar el tiempo desde que se conecta el dispositivo hasta que el tiempo se acabe, una vez esto suceda se desconecta el dispositivo para así darle conexión a nuevos dispositivos. 
La forma de saltarse este contador es usar una [Conexión VPN](https://github.com/SemilleroSeguridadInformatica/Sem-Security/wiki/VPN-VS-Proxy).

## Redes WEP
Las redes WEP son redes que si tienen un cifrado, el cifrado que usa es el [RC4](https://es.wikipedia.org/wiki/RC4) para confidencialidad y el [CRC-32](https://es.wikipedia.org/wiki/Verificaci%C3%B3n_de_redundancia_c%C3%ADclica) para realizar una revisión de integridad,y por medio de la compuerta lógica XOR se cifran los datos tal como se ve en la siguiente imagen: ![WEP-XOR](https://github.com/SemilleroSeguridadInformatica/Sem-Security/blob/master/imagenes%20Wiki/WEP-XOR.png)

Wired Equivalent Privacy. (2017, March 6). Recuperada de https://goo.gl/FTfVLc .

## Redes WPA
Las redes WPA (WiFi protected Access) son redes que se crearon con la intención de corregir las deficiencias en seguridad de las redes WEP, esto con la intención de mejorar sus seguridad y así poder tener una mejora en cuanto a la protección de los datos que se trasmiten, WPA fue creado por [WiFi Alliance](https://es.wikipedia.org/wiki/Wi-Fi_Alliance), las redes WPA permiten el uso de un servidor (normalmente es un servidor [RADIUS](https://es.wikipedia.org/wiki/RADIUS)) para realizar la autentificación, aun así este servidor se omite usando una clave pre compartida al igual que WEP y esta es requerida para todos los dispositivos que deseen conectarse a la red.
## Redes WPA2
Las redes WPA2 (WiFi Protected Access version 2) fue en realidad una actualización a la versión anterior de las redes WPA, en esta actualización se dividieron las redes WPA y WPA2 en personales y empresariales, las redes personales conocidas como "WPA-personal" o "WPA2-personal" son las redes en las cuales se pre-comparten la claves de acceso, mientas que las empresariales son las que el servidor da el acceso por medio de la autentificación que el sys-admin (System Administrator) decida poner.
## Conceptos
* **Listas blancas:** Listas donde se almacenan las direcciones MAC de los dispositivos admitidos en la red.
* **Spoofing de MAC:** Tomar la dirección MAC de un equipo y hacerse pasar por el.