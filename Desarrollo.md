Lo primero que realizamos fue agregar los elementos que vamos a utilizar, los cuales son:
PC
Laptop
Smartphone
Tablet
Cable Modem
Wireless Router WRT300N
Cloud
Server

De esta manera creamos la topología de nuestra red. 
 

IMAGEN


Como siguiente paso realizaremos las conexiones, empleando el cable de cobre para conectar la PC con el Wireless Router WRT300N mediante los puertos Ethernet de ambos dispositivos, con el mismo tipo de cable conectamos el router con el cable modem, pero esta vez la conexión en el Wireless Router será en el puerto de internet; seguido de esto usamos un cable coaxial para conectar el cable modem con la nube y por último conectamos la nube con el servidor con otro cable de cobre. Finalmente quedando la conexión de la siguiente manera. 



Como siguiente paso configuraremos los dispositivos de red; iniciaremos la configuración con el Router, ingresando a la GUI, luego a Wireless donde cambiaremos el nombre de la red.



En el router nos dirigimos a la ventana Setup y configuramos el servidor DHCP para que automáticamente asigne las direcciones IP a los diferentes dispositivos. Elegimos desde donde inicia y cuantos dispositivos se podrán conectar, es decir en nuestro caso el rango va de 100 - 149 (cambia el último número de nuestra dirección Ip). Por último, en el router ingresamos la dirección del DNS. 


