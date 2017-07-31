# Hacking WiFi

## Redes Abiertas

### Bloqueo de MAC
Uno de los métodos de protección más comunes en las redes abiertas y en algunas cerradas es el bloqueo de las direcciones físicas (MAC), de este modo solo los dispositivos con las direcciones aceptadas dentro de las [listas blancas](https://github.com/SemilleroSeguridadInformatica/Sem-Security/wiki/Hacking-WiFi#conceptos) de los AP, routers o diferentes dispositivos red. 
La forma de saltarse esta seguridad es simplemente hacer un [spoofing de MAC](https://github.com/SemilleroSeguridadInformatica/Sem-Security/wiki/Hacking-WiFi#conceptos) con una de las aceptadas dentro de las listas.

### Contabilización de tiempo
Uno de los métodos comunes para limitar el acceso a una red WiFi abierta es contabilizar el tiempo de conexión; lo que se hace es contar el tiempo desde que se conecta el dispositivo hasta que el tiempo se acabe, una vez esto suceda se desconecta el dispositivo para así darle conexión a nuevos dispositivos. 
La forma de saltarse este contador es usar una [Conexión VPN](https://github.com/SemilleroSeguridadInformatica/Sem-Security/wiki/VPN-VS-Proxy).

## Redes WEP
El principal problema de las redes WEP esta en su implementación del vector de iniciación de su algoritmo [RC4](https://es.wikipedia.org/wiki/RC4), ya que utiliza un enfoque directo y predecible para incrementar el vector de un paquete a otro, lo que hace que predecir los vectores de inicialización (IV) se haga relativamente fácil, en especial a que la cantidad de paquetes que se crean permite la captura de multiples paquetes con los mismos vectores de inicialización, permitiendo así un rompimiento del cifrado, la ampliación de las claves solo hará que el tiempo necesario para la ruptura de la clave sea mas extenso mas no va a impedir su rompimiento, estas redes permiten hacer un ataque de fuerza bruta con el cual no es necesario un diccionario.

Los programas principalmente usados para realizar ataques a esta red se pueden encontrar en [wifislax](http://www.wifislax.com/) y la suite de herramientas de [aircrack-ng](https://www.aircrack-ng.org/)

## Redes WPA
Dentro de las protecciones principales de las redes WPA se encuentra el cifrado que usa la misma red para su protección, la comprobación de redundancia cíclica ([CRC](https://es.wikipedia.org/wiki/Verificaci%C3%B3n_de_redundancia_c%C3%ADclica)) que hace WEP es actualizada con un código de integridad del mensaje (MIC, también conocido como Michael), gracias a este el ataque de modificación del mensaje que en WEP era permitido no es permitido en las redes WPA, otro factor de seguridad de estas redes es la prevención de ataques de repetición gracias al contador de tramas que posee este algoritmo.

## Conceptos
* **Listas blancas:** Listas donde se almacenan las direcciones MAC de los dispositivos admitidos en la red.
* **Spoofing de MAC:** Tomar la dirección MAC de un equipo y hacerse pasar por el.