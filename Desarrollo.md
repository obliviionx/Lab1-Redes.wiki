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
 

![image](https://user-images.githubusercontent.com/87861344/183540531-dcbdf5b6-322e-44cb-9c73-a9ae92687407.png)


Como siguiente paso realizaremos las conexiones, empleando el cable de cobre para conectar la PC con el Wireless Router WRT300N mediante los puertos Ethernet de ambos dispositivos, con el mismo tipo de cable conectamos el router con el cable modem, pero esta vez la conexión en el Wireless Router será en el puerto de internet; seguido de esto usamos un cable coaxial para conectar el cable modem con la nube y por último conectamos la nube con el servidor con otro cable de cobre. Finalmente quedando la conexión de la siguiente manera. 

![image](https://user-images.githubusercontent.com/87861344/183540597-288cfc53-a9fb-4552-8efa-9057b66ea0b1.png)


Como siguiente paso configuraremos los dispositivos de red; iniciaremos la configuración con el Router, ingresando a la GUI, luego a Wireless donde cambiaremos el nombre de la red.

![image](https://user-images.githubusercontent.com/87861344/183540621-80c1d891-8c6c-430a-b2e5-5492f257126a.png)


En el router nos dirigimos a la ventana Setup y configuramos el servidor DHCP para que automáticamente asigne las direcciones IP a los diferentes dispositivos. Elegimos desde donde inicia y cuantos dispositivos se podrán conectar, es decir en nuestro caso el rango va de 100 - 149 (cambia el último número de nuestra dirección Ip). Por último, en el router ingresamos la dirección del DNS. 

![image](https://user-images.githubusercontent.com/87861344/183540642-baf35dd9-6507-42e3-9b75-be7ce8c5a164.png)

Continuamos configurando la nube, agregando el PT-CLOUD-NM-1CFE.

![image](https://user-images.githubusercontent.com/87861344/183540695-b33d54a0-4c1a-49f5-a2d3-9c7ec999ab74.png)

Luego pasamos al apartado de “config” y activamos en el Ethernet6 “Provider Network” por cable. 

![image](https://user-images.githubusercontent.com/87861344/183540728-b114de39-2ab7-4d71-a577-787ebb76a8da.png)

