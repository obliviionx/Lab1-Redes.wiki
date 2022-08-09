Lo primero que realizamos fue agregar los elementos que vamos a utilizar, los cuales son:

* PC
* Laptop
* Smartphone
* Tablet
* Cable Modem
* Wireless Router WRT300N
* Cloud
* Server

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

Luego especificamos el puerto de origen y el puerto de destino en el apartado de “cable”.

![image](https://user-images.githubusercontent.com/87861344/183542610-58c864d4-f579-4588-ad32-fd870f617a0d.png)

Con esto finalizamos la configuración de la nube. 

Procedemos a configurar el servidor, en este, activamos el DHCP, renombramos el “Pool Name”, agregamos en default gateway y DNS Server la misma dirección de DNS que pusimos en el DNS del router; como dirección IP de inicio ponemos la misma de DNS pero finalizando con un “1”.

![image](https://user-images.githubusercontent.com/87861344/183542657-2cb9b635-a736-4490-a38d-974ffef9e084.png)

Agregamos la configuración DNS del servidor para facilitar la conexión de la familia Pérez.

![image](https://user-images.githubusercontent.com/87861344/183542693-35d51c2e-f16d-4605-93f5-c92ac0200305.png)

Configuramos el Gateway/DNS en el apartado de “Settings”.

![image](https://user-images.githubusercontent.com/87861344/183542732-9b264433-c245-4525-8b2e-f77e31a9d963.png)

Por último, en el servidor configuramos la interfaz poniendo la IP y la subnet mask. 

![image](https://user-images.githubusercontent.com/87861344/183542781-27b2c3a3-aeb8-4d34-b4d7-125281e09612.png)

Finalizando el proceso de conexión y configuración, conectaremos la laptop al router, para esto primero tenemos que agregar el dispositivo WPC300N al portátil, el cual va a permitir que se realice la conexión inalámbrica. 

![image](https://user-images.githubusercontent.com/87861344/183545810-a68a5ff8-9319-4937-be8c-5d6d55fd58cf.png)

Ya teniendo el dispositivo listo, se realiza la conexión a la red de internet.

![image](https://user-images.githubusercontent.com/87861344/183545856-b3013508-e7af-4cd3-a386-164b7b76d502.png) 

Con esto, todo queda conectado y configurado para conectarse a la red. Para facilitar la conexión simplemente en los dispositivos se activa el DHCP para que genere la dirección IP automática y el dispositivo quede listo para navegar por internet.

![image](https://user-images.githubusercontent.com/87861344/183546412-df603274-1930-4cac-9ba6-815f4bec2cba.png)

Ahora simplemente ingresamos al navegador de cualquier dispositivo y verificamos que todo esté en perfecto estado y funcionando.

![image](https://user-images.githubusercontent.com/87861344/183546457-ce4be9e4-ad70-4c55-95c1-a2826b6c4f60.png)

De esta manera logramos que toda la familia Peréz tenga acceso a la página web de cisco.com y pueda navegar por internet de manera sencilla. Para realizar la conexión de más dispositivos como laptops y celulares extra usamos un access point, quedando la red de la siguiente manera. 

![image](https://user-images.githubusercontent.com/87861344/183546509-d745ee5d-4f85-4f4c-904d-c4a08b3013c9.png)


