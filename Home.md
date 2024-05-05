# Subneteo, Configuración y simulación de LAN basada en IPv4

## Objetivos del laboratorio


* Construir redes LAN y WAN con el objetivo de simular la conectividad a una página web desde un campus universitario.
* Configurar el servicio DHCP para asignar direcciones IP de forma dinámica.
* Configurar el servicio DNS para asignar un nombre a la página web.

## Conexión de los dispositivos y configuración básica

En primer lugar, el grupo del laboratorio hizo uso del modo físico del programa _Packet Tracer_ para acceder al cableado estructurado realizado anteriormente (Sala de Redes), de esta forma, se realizaron las conexiones solicitadas para la topología de red.

![image](https://github.com/Ayala217/Wiki-Lab-3/assets/140421850/08f90087-6d46-460d-acad-faf8d5421a61)

##### _Fig1_ , Asignaciones de los puertos de los switches a los nodos terminales.

Con la topología de red montada, el siguiente paso fue realizar las configuraciones básicas de los switches y del router, además, se configuró el protocolo STP en los switches con el fin de evitar bucles y por ende, el mal funcionamiento de la comunicación de datos entre nodos terminales. El protocolo STP utilizado fue el RSTP (Rapid Spanning Tree Protocol), el cual cumple la misma función que el protocolo STP, con la adición de que incluye mejoras en la rapidez y eficacia del mismo. Por consiguiente, se escogió al _Switch 3_ como el puente raíz, debido a que está ubicado de forma central en la red LAN del Campus, de esta forma, se maximiza la eficacia de dicho protocolo.

El siguiente paso, fue el de realizar la configuración básica del Router, además de habilitar el protocolo RIP mediante los siguientes comandos:

![image](https://github.com/Ayala217/Wiki-Lab-3/assets/140421850/1df934db-52bb-4bd0-b697-b76f8b3e2993)

De esa forma, se asigna el protocolo RIP a la network a la que se desea conectar.

![image](https://github.com/Ayala217/Wiki-Lab-3/assets/140421850/efcf22c7-bca1-47d8-9ca1-74742c068852)
 
##### _Fig2_ , Topología de red del Campus.

## Creación y configuración de las VLAN

Para la red Campus se solicitó la creación de VLAN con el fin de segmentar la red para varios departamentos de la Universidad, por lo que el siguiente paso fue el de crear y asignar dichas VLAN, las cuales eran:

![image](https://github.com/Ayala217/Wiki-Lab-3/assets/140421850/a36a8e89-5d08-49b1-bc63-217e1dd021f9)

##### _Fig3_ , VLAN de la red Campus.

Teniendo en cuenta la información de las redes VLAN, el grupo del laboratorio creó dichas redes virtuales en los switches de la red Campus siguiendo las instrucciones mostradas en la _Fig4_.

![image](https://github.com/Ayala217/Wiki-Lab-3/assets/140421850/d9e2119a-a115-4457-a05e-3b14a95060d1)

##### _Fig4_ , Instrucciones para la realización de VLAN.

Realizando el procedimiento mostrado anteriormente, los puertos de los switches resultaron de la siguiente forma:

* _FastEthernet0/7-10_ para la VLAN Biblioteca
* _FastEthernet0/11-15_ para la VLAN Estudiantes
* _FastEthernet0/16-20_ para la VLAN Profesores
* _FastEthernet0/21-24_ para la VLAN Servicio Técnico
* _FastEthernet0/2-6 y GigabitEthernet0/1-2_ como enlaces troncales con la VLAN nativa

## Configuración del servicio DHCP

Después de haber creado y configurado las redes VLAN, el grupo del laboratorio decidió que el siguiente paso fue el de configurar el servicio DHCP con el fin de asignar direcciones IP a todos los nodos terminales de la topología de red, de este modo, fue necesario utilizar un servidor para dicho servicio, pues es una de las funcionalidades de los servidores.

El procedimiento realizado fue el siguiente:

#### Paso 1. Acceder al servicio "DHCP" desde el servidor

![image](https://github.com/Ayala217/Wiki-Lab-3/assets/140421850/462abe6e-966b-49bf-9e9c-65ac511d9805)

##### _Fig5_ , Pestaña de servicios de un servidor.

#### Paso 2. Especificar desde que dirección IP se desea que el servicio empiece a asginar direcciones según cada VLAN

![image](https://github.com/Ayala217/Wiki-Lab-3/assets/140421850/ec1843f2-0d76-43d7-b30a-c069aeeb25d7)

##### _Fig6_ , Pestaña del servicio DHCP del servicio.

Por ejemplo, en este caso se observa la asignación de direcciones para la VLAN 40, la cual pertenece a la red de profesores.

#### Paso 3. Repetir el proceso anterior para cada VLAN

![image](https://github.com/Ayala217/Wiki-Lab-3/assets/140421850/823e9e51-6b88-40c9-8c28-d629ab137052)

##### _Fig7_ , Configuración del servicio DHCP por VLAN.

Cabe recalcar, que sin la asignación de VLAN por puertos de los switch, no sería posible configurar este servicio, pues este identifica las VLAN asignadas a los puertos de los switch y asigna las direcciones IP según la VLAN de cada puerto, por lo que fue necesario realizar primero las asignaciones de VLAN para el correcto funcionamiento del servicio DHCP. Por otra parte, durante el proceso de configuración de las redes VLAN en el router, fue necesario añadir un nuevo comando: _iphelper-address_, el cual permite que el router "[...]reciba  las solicitudes UDP en formato de broadcast y las reenvía como paquetes unicast a una dirección IP específica, que en este caso es la dirección IP del DHCP Server." (ClassVirtual), por lo que para el presente caso, el comando completo sería: _iphelper-address 129.12.0.5_, la cual es la dirección IP del servidor DHCP de la red campus.

## Interconexión entre redes LAN

En siguiente lugar, el grupo del laboratorio necesitaba simular la conexión entre dos redes que se encontraban a grandes distancias, por lo que una vez terminada toda la configuración de la red Campus, se realizó el siguiente procedimiento para realizar una conexión WAN:

#### Paso 1. Añadir el módulo _HWIC-2T_ a los routers de interconexión (R1 y Router2)

![image](https://github.com/Ayala217/Wiki-Lab-3/assets/140421850/8a999284-0442-45ea-a52c-bb839c51ab28)

##### _Fig8_ Pestaña física de un Router.

#### Paso 2. Asignar dirección IP al puerto serial de ambos router

![image](https://github.com/Ayala217/Wiki-Lab-3/assets/140421850/4b7ebb3b-900e-4e5f-b7a3-2cb5e28be522)

##### _Fig9_ Asignación de dirección IP al puerto serial.

#### Paso 3. Configurar la dirección de red desde cada Router

![image](https://github.com/Ayala217/Wiki-Lab-3/assets/140421850/08a295c8-c133-433e-9272-854c7dd847d8)

##### _Fig10_ Pestaña _Static_ del dispositivo Router.

En el presente paso se especifica la dirección de red a la que el router se va a conectar, por lo que desde el router de la red campus, se asigna la dirección de red donde se aloja el servidor Web, y desde el router de los servidores Web y DNS, se asigna la dirección de red campus, de este modo, se logra una conexión entre redes distintas alojadas en grandes distancias.

## Configuración del servicio DNS y HTTP

Después de haber interconectado la red Campus y la red de servidores, se realizó el siguiente procedimiento:

![image](https://github.com/Ayala217/Wiki-Lab-3/assets/140421850/68092dbd-74da-452d-b78b-6adbc17cfeec)

##### _Fig11_ Servicio DNS en el servidor.

1. Desde la pestaña del servicio DNS del servidor, se asigna un nombre a la página, el cual en este caso es "jj.estudiantes.net".
2. Se asigna la dirección IP del servidor Web en el cmapo _Address_.

Como resultado, el servicio DNS va a traducir el nombre colocado para la página como la dirección IP del servidor Web, de este modo, los usuarios no tendrán la necesidad de escribir la dirección del servidor Web cada vez que requieran acceder a la página web. Por otra parte, es necesario mencionar que para el correcto funcionamiento del servicio, es obligatorio asignar correctamente las direcciones IP del servidor Web y DNS, además de asignar la dirección DNS a cada servidor y nodo terminal de toda la topología de red.

En siguiente lugar, desde el servidor Web, el grupo del laboratorio accedió al servicio HTTP del servidor Web con el fin de personalizar la página web solicitada.

![image](https://github.com/Ayala217/Wiki-Lab-3/assets/140421850/90d859c3-ff9a-4e5c-916a-4cecf2e3397f)

##### _Fig12_ Pestaña HTTP del servidor Web.

![image](https://github.com/Ayala217/Wiki-Lab-3/assets/140421850/7b866652-674f-4c3d-af16-f7afe8271ff8)

##### _Fig13_ Código HTML de la página Web.

### Visualización de la página web

![image](https://github.com/Ayala217/Wiki-Lab-3/assets/140421850/ec073c63-0c1d-4976-9e0d-0f399e8e5ac9)

##### _Fig14_ Página web vista desde el computador 6.

## Configuración del controlador LAN para la conexión inalámbrica de los dispositivos

Para la realización del presente procedimiento fue necesario hacer uso de los dispositivos _Wireless LAN controller (WLC-3504) y Light Weight Access Point (3702i)_ con el fin de crear una conexión inalámbrica para dispositivos como laptops, smartphones y tablets.

### Procedimiento realizado

#### Paso 1. Realizar la configuración de direcciones IP y default gateway en el WLC.

#### Paso 2. Conectar un computador directamente al WLC y comprobar la conexión entre ambos dispositivos mediante el comando _ping_.

#### Paso 3. Acceder a la pestaña _Web Browser_ desde el computador conectado al WLC, e ingresar la dirección IP del WLC.

#### Paso 4. Llenar los campos solicitados con la dirección IP y default gateway del dispositivo WLC y guardar dicha configuración.

#### Paso 5. Acceder nuevamente a la dirección IP del WLC desde la pestaña _Web browser_ del computador, aunque con el prefijo https, por ejemplo: "https:/129.12.0.4".

#### Paso 6. Desde la pestaña de WLANs, crear las WLAN para cada VLAN de la red.

![image](https://github.com/Ayala217/Wiki-Lab-3/assets/140421850/75574542-cbaf-40f0-84cc-b98b0995b91e)

##### _Fig15_ Pestaña WLAN del controlador WLC.

#### Paso 7. Desde la subpestaña _AP Groups_, acceder a la sección WLANs y añadir las WLANs creadas anteriormente, además de asginar a cada una el Access Point de la red campus, el cual en este caso es: "Light Weight Access Point 0"

![image](https://github.com/Ayala217/Wiki-Lab-3/assets/140421850/a7a69557-a1db-4541-9905-b882e18ec2c6)

##### _Fig16_ Pestaña AP group

#### Paso 8. En la configuración del dispositivo AP, se accede a la pestaña WLC y se asigna la dirección IP del WLC.

![image](https://github.com/Ayala217/Wiki-Lab-3/assets/140421850/f9aa15b8-a4e0-487d-b0e7-7f583043063e)

##### _Fig17_ Pestaña WLC del AP.

#### Paso 9. Desde la pestaña Wireless de cada dispositivo inalámbrico, se coloca en el SSID el nombre de la red, y en el campo _PSK Pass Phrase_ se coloca la contraseña asignada anteriormente en la configuración de las WLANs del WLC.

Una vez realido este proceso, el grupo del laboratorio observó como los dispositivos inalámbricos se conectaron al dispositivo AP, permitiendo así la conexión con los demás dispositivos de la red, además del acceso a la página web personalizada.

### Resultado de la topología de red

![image](https://github.com/Ayala217/Wiki-Lab-3/assets/140421850/689210a1-ce0c-43f3-90f9-0380df447254)

##### _Fig18_ Topología de red.

## Subneteo y tabla de direccionamiento

| Dispositivo | Interfaz | Dirección IP | Máscara de subred | Puerta de enlace |
|--------------|--------------|--------------|--------------|--------------|
| PC0    | Fa0/21    | 129.12.55.10    | 255.255.255.0    | 129.12.55.1    |
| PC1    | Fa0/16    | 129.12.40.10    | 255.255.248.0    | 129.12.40.1    |
| PC2    | Fa0/11    | 129.12.20.10    | 255.255.255.0    | 129.12.20.1    |
| PC3    | Fa0/7   | 129.12.35.10    | 255.255.255.0    | 129.12.35.1    |
| PC4    | Fa0/22    | 129.12.55.11    | 255.255.255.0    | 129.12.55.1    |
| PC5    | Fa0/17    | 129.12.40.11    | 255.255.248.0    | 129.12.40.1    |
| PC6    | Fa0/12    | 129.12.20.11    | 255.255.255.0    | 129.12.20.1    |
| PC7    | Fa0/8   | 129.12.35.11    | 255.255.255.0    | 129.12.35.1    |
| PC8    | Fa0/23    | 129.12.55.12    | 255.255.255.0    | 129.12.55.1    |
| PC9    | Fa0/18    | 129.12.40.12    | 255.255.248.0    | 129.12.40.1    |
| PC10    | Fa0/13    | 129.12.20.12    | 255.255.255.0    | 129.12.20.1    |
| PC11   | Fa0/9   | 129.12.35.12    | 255.255.255.0    | 129.12.35.1    |
| WLC-3504   | Gi0/1   | 129.12.0.4    | 255.255.255.0    | 129.12.0.1    |
| Server-dhcp   | Fa0/3   | 129.12.0.5    | 255.255.248.0    | 129.12.0.1    |
| R1   | Fa0/0   | 129.12.0.1    | 255.255.248.0    | NA    |
| R1   | Fa0/0.20   | 129.12.20.1    | 255.255.248.0    | NA    |
| R1   | Fa0/0.35   | 129.12.35.1    | 255.255.248.0    | NA    |
| R1   | Fa0/0.40   | 129.12.40.1    | 255.255.248.0    | NA    |
| R1   | Fa0/0.55   | 129.12.55.1    | 255.255.255.0    | NA    |
| R1   | Serial0/3/0   | 11.131.3.1    | 255.255.255.0    | NA    |
| R2   | Serial0/3/0   | 11.131.3.2    | 255.255.255.0    | NA    |
| R2   | Fa0/0   | 209.174.52.1    | 255.255.255.0    | NA    |
| Server DNS   | Fa0/0   | 209.174.52.11    | 255.255.255.0    | 209.174.52.1    |
| Server Web   | Fa0/0   | 209.174.52.12    | 255.255.255.0    | 209.174.52.1    |
| Smartphone-estudiante   | Wireless   | 129.12.0.20    | 255.255.248.0    | 129.12.0.1    |
| Tablet-estudiante   | Wireless   | 129.12.0.17    | 255.255.248.0    | 129.12.0.1    |
| Wireless host_profesor   | Wireless   | 129.12.0.12    | 255.255.255.0    | 129.12.0.1    |
| Wireless host_estudiante   | Wireless   | 129.12.0.15    | 255.255.248.0    | 129.12.0.1    |
| Wireless host_técnico   | Wireless   | 129.12.0.16    | 255.255.248.0    | 129.12.0.1    |

Según lo solicitado por el contexto de la red, las VLAN 35, 20 y 40 requieren 1024 clientes, y la VLAN 55 requiere 254 clientes, por lo que para ello, fue necesario aplicar las siguientes transformaciones a las direcciones dadas:

* Para las redes que soliciten 1024 clientes, se utilizó la fórmula mostrada en la _Fig19_ de la siguiente forma:

![image](https://github.com/Ayala217/Wiki-Lab-3/assets/140421850/29a3b5db-d51a-4043-a326-60ed3d176b9d)

##### _Fig19_ Fórmula para calcular en número de hosts en la red.

Donde n es igual al número de 0s en la máscara de subred.

2^{11} - 2 = 2046 clientes disponibles en la red.

Si bien sobrepasa lo solicitado, no era posible utilizar un menor valor debido a que no alcanzaría para el número de clientes solicitado.

* Para las redes que soliciten 254 clientes, la fórmula se utilizó de la siguiente forma:

2^{8} - 2 = 254

En este caso se tiene exactamente el número de clientes solicitados para la red.

## Retos encontrados en el laboratorio

* En la configuración del servicio DHCP, se presentó un problema debido a que los nodos terminales no estaban logrando obtener una dirección IP de dicho servicio, y aunque se comprobó que los nodos terminales tenían conexión con el servidor, el servicio seguía sin funcionar. El grupo del laboratorio se dió cuenta que no se había hecho una correcta configuración en el router, puesto que no se había utilizado el comando _iphelper-address_, y sin ello, el servicio no funcionaba.

* Si bien se logró configurar el dispositivo WLC y AP para la conexión inalámbrica de la red, fue un desafío para el grupo del laboratorio averiguar cómo se debía configurar dichos dispositivos, por lo que fue necesario recurrir a internet y preguntar a compañeros de clase por la configuración de los dispositivos.

## Trabajo en equipo

La presente sección cuenta con el objetivo de detallar el procedimiento realizado para el laboratorio, pues como grupo se empezó a diseñar la topología de red y durante el desarrollo del labortario surgieron obstáculos como los anteriormente mencionados, por lo que, para optimizar el tiempo de realización del laboratorio, cada integrante investigaba como solucionar los retos presentados, dando como resultado la efectividad en la realización de la presente práctica.

## Conclusiones

El desarrollo de la simulación de una red WAN con servicios como DHCP, DNS y HTTP han reforzado el aprendizaje del grupo del laboratorio mediante la observación del funcionamiento de dichos servicios, por otra parte, también se han aprendido las aplicaciones de las temáticas vistas en clase mediante la aplicación de un contexto real al presente laboratorio, por ejemplo, se ha observado la importancia del servicio DHCP para evitar pérdidas de tiempo en un contexto donde muchas personas necesitan conectarse a una red. Finalmente, es importante mencionar como en cada práctica de laboratorio el grupo va adquiriendo experiencia al momento de realizar configuraciones y conexiones de los dispositivos, lo cual se evidencia mediante la agilidad de realización de dichos procedimientos.

## Bibliografía

ClassVirtual. Configuración de IP Helper Address Cisco. https://eclassvirtual.com/configuracion-de-ip-helper-address-cisco/





















