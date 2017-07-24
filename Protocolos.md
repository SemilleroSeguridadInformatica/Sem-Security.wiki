# Protocolos

## Protocolo TCP/IP
Este protocolo trabaja en conjunto con el protocolo IP para dar la fiabilidad de una entrega segura de paquetes puesto que hace una revisión constante de los paquetes que recibe, y así impide la pérdida o daño de paquetes. El protocolo TCP/IP es altamente escalable, por lo que puede ser utilizado tanto en redes pequeñas como en redes muy amplias.

## Protocolo Internet (IP)
Los paquetes enviados por este protocolo son tratados de forma independiente de los demás paquetes. La entrega no esta garantizada por lo que los paquetes se pueden perder, duplicar, retrasar o entregar sin un orden. Este servicio hace todo lo posible por entregar la cantidad de paquetes pedidos.

![](https://github.com/SemilleroSeguridadInformatica/Sem-security/blob/master/imagenes%20Wiki/Datagrama%20IPv4.png)
Sánchez, G. Arquitectura TCP/IP. Datagrama. Recuperado de https://drive.google.com/file/d/0B7LJo9q4yVw6RE5NWmhldmg2NW8/view

## Protocolo UDP
El protocolo UDP se caracteriza principalmente por ser la contra parte del protocolo TCP ya que este no se centra en una conexión esto lo hace muy rápido en la trasmisión de paquetes pero poco fiable en la entrega de estos, razón por la cual es muy usado en programas que no requieran fiabilidad en la trasmisión como Skype, Juegos online, entre otros.

## Protocolo DHCP
DHCP(Dynamic Host Configuration Protocol) es el protocolo de configuración "automática" de los datos requeridos para una conexión, datos tales como dirección IP local, mascara de red y puerta de enlace, las direcciones asignadas son marcadas como ocupadas en la lista pre-configurada y una vez liberadas son asignadas de nuevo a otro equipo.

## Protocolo ARP
ARP(Address Resolution Protocol) es el protocolo de detección de dirección de hardware de una máquina (MAC), de esta forma es como la capa de enlace puede enviar los paquetes a las maquinas correctas en el momento que sea necesario permitiendo así una comunicación entre los dispositivos.

### Domain Name System (DNS)
DNS(Domain Name System) es el sistema de nomenclatura de Internet o redes privadas, es usado para realizar una "traducción" de un nombre a su respectiva dirección IP o por el contrario realizar lo mismo desde una dirección IP a un nombre, de esta forma la dirección IP 74.125.141.99 se convierte en www.google.com