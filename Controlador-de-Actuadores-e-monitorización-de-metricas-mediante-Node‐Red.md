# Dashboard 
![image](https://github.com/user-attachments/assets/69d9ed4e-c0e4-451c-a520-3592eec901d7)  
## Recepción de datos    
Nesta imaxe podemos observar os nodos usados para a realización desta práctica. Respecto a recepción de datos esta consta dunha entrada MQTT que recibe todas as mansaxes no topico _**devices/NAPIoT-P2Vigo/**_ . Como se pode comprobar no codigo actualmente estamos publicando o CO2 en _devices/NAPIoT-P2Vigo/CO2_ e a temperatura en _devices/NAPIoT-P2Vigo/Temp_. Gracias os bloques de función selecionamos respectivamente as mensaxes publicadas nos tópicos que nos interesan e envianse a unha grafica na que podemos observar un histórico.  
![image](https://github.com/user-attachments/assets/cce1678b-6b7f-4207-a94c-47350766e090)  
Codigo de filtrado de mensaxes nos nodos function:  

`if (msg.topic == "devices/NAPIoT-P2Vigo/CO2")
    return msg`  

`if (msg.topic == "devices/NAPIoT-P2Vigo/Temp")
    return msg;`
## Actuadores
En canto os actuadores contamos con dous botons en cada apartado que cambia o estado ente ON/OFF para o ventilador e OPEN/CLOSE para as ventanas. Esta información e publicada en _**devices/NAPIoT-P2Vigo-Rec**_ donde o noso código escoitará e cada vez que reciba unha actualización realizará as accións necesarias.
