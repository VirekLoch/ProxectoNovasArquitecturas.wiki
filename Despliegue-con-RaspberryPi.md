# Recollida de datos
Para a recollida de datos configuramos na Raspberry tanto NodeRed como o broker MQTT. Neste caso con cambiar a IP no codigo da practica anterior polo da Raspberry xa conseguiriamos conectar correctamente ambos dispositivos.  
![image](https://github.com/user-attachments/assets/68b1020b-3b6f-44bf-9b8f-c07b992f8c09)

# Engadindo o Dashboard
O igual que nas anteriorees prácticas creamos o dashboard que nos permita controlar osactuadores de forma remota dende a Raspberry.  
![image](https://github.com/user-attachments/assets/e6acc7d7-b184-4836-bec7-f3ffbe943237)

# Conectando a Raspberry  
De cara a conexión coa Raspberry debemos lanzar o seu broker MQTT o igual que facemos no clouledt usando o arquivo mosquitto.conf. Isto permite a Raspberry recibir mensaxes MQTT dende o nodo. Isto e dado que se configuramos mosquitto como indica na practica o broker MQTT funciona únicamente de forma loal na Raspberry. Para a configuración da Raspberry como un servidor na neboa o único que temos que facer e que a primeira conexión realicese a IP da raspberry mentres que se temos que realizar unha reconexión por caida o nodo conectarase o Cloudlet. 
![image](https://github.com/user-attachments/assets/e2f77b07-2327-4cf8-843d-a6040973316f)  
![image](https://github.com/user-attachments/assets/1355e914-9a19-4e68-ac77-98603895e740)  
Como se pode observar nesta última captura despois da publicacion das duas primeiras mensaxes a Raspberry deixa de funcionar enton intenta conectarse agora si o cloudlet. E a continuación podemos ver como tras a caida o servidor mosquitto do cloudlet comeza a recibir mensaxes.  
![image](https://github.com/user-attachments/assets/713d27f5-0a41-4826-9322-2538d5326926)
  



