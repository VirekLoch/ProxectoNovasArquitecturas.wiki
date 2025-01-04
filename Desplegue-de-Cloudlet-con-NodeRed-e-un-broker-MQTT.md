# Inicio  
Tras instalar NodeRed e o broker MQTT no noso dispositivo que funcionará como Cloudlet procedemos a recrear os nodos usados en anteriores prácticas.  
![image](https://github.com/user-attachments/assets/b4d473b3-2823-4152-81bc-55c58086b931) 
# Conectando os dispositivos 
Tras iso lanzaremos o broker mediante un arquivo mosquitto.conf que será da seguinte forma:
`listener 1883  
allow_anonymous true`  
Unha vez executado aseguraremonos de conectar tanto o nodo como o NodeRed a IP do noso dispositivo dentro da rede. Para isto aseguramosnos que todos os dispositivos estean conectados a mesma subrede.  
# Comprobando os resultados
Se seguimos os pasos poderemos ver que no dashboard mostranse a gráfica cos datos e podemos interactuar cos actuadores da mesma forma que na práctica anterior.  
![image](https://github.com/user-attachments/assets/5105f104-900a-44eb-94ca-568e921313ca)
![image2](https://github.com/user-attachments/assets/4d6ed8e4-6c1e-4452-a260-e55f902c37be)
