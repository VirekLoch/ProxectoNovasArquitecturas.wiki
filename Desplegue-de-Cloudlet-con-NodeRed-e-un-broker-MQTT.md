# Inicio  
Tras instalar NodeRed e o broker MQTT no noso dispositivo que funcionará como Cloudlet procedemos a recrear os nodos usados en anteriores prácticas.  
![image](https://github.com/user-attachments/assets/881441e4-9a13-41d2-a32b-17eabb8a32be)   
# Conectando os dispositivos 
Tras iso lanzaremos o broker mediante un arquivo mosquitto.conf que será da seguinte forma:
`listener 1883  
allow_anonymous true`  
Unha vez executado aseguraremonos de conectar tanto o nodo como o NodeRed a IP do noso dispositivo dentro da rede. Para isto aseguramosnos que todos os dispositivos estean conectados a mesma subrede.  
Se se conectan de forma axeitada veremos na cmd onde temos executado mosquitto comezan a verse mensaxes de publiacacións e como estes son enviados a o Node-Red. Podemos ver tamén unha mensaxe publicada dende o Node_Red que corresponde a unha mensaxe do Node-Red para activar un dos actuadores.  
![image](https://github.com/user-attachments/assets/b7287e53-9f55-4551-80b7-818a638c1cd1)   
# Comprobando os resultados
Se seguimos os pasos poderemos ver que no dashboard mostranse a gráfica cos datos e podemos interactuar cos actuadores da mesma forma que na práctica anterior.  
![image](https://github.com/user-attachments/assets/5105f104-900a-44eb-94ca-568e921313ca)
![image2](https://github.com/user-attachments/assets/4d6ed8e4-6c1e-4452-a260-e55f902c37be)  


