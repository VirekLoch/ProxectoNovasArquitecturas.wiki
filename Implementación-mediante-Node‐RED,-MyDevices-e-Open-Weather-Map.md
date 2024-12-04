# Arquitectura Cloud Computing
A continuación poderemos ver un esquema de como funcionaría todo o sistema.

![Diagrama sin título drawio (1)](https://github.com/user-attachments/assets/c4115a48-eec2-4db0-b36f-7de68c6ced39)

No diagrama podemos observar que tanto os sistemas replicados e os usuarios de xestión están semi incluídos na capa de rede local. Isto e así para indicar a posibilidade de que se topen dentro da mesma rede, e que, inda non sendo así estes están moi preto do usuario final. Contamos ademais cunha base de datos na que gardar o histórico das lecturas e a integración con Open Weather Map que como veremos mais adiante axudaranos a mellorar o noso sistema.

# MyDevices e Broker MQTT
Para comezar crearemos en MyDevices o sensor de temperatura e CO2 que se comunicará mediante MQTT con FlowFuse.
![image](https://github.com/user-attachments/assets/7e8108ec-78e9-4324-8da0-5a28f1f46e20)
Usaremos un sensor ATIM Air Quality - CO2 Sensor Indoor THAQ v1.0 nesta simulación posto que e o máis similar o SCD30 que usaremos máis adiante.

Unha vez implementado o sensor en MyDevices, publicaremos no broker MQTT de test.mosquitto.org no tópico **devices/MUIoT-UVigo1**
![image](https://github.com/user-attachments/assets/ff55a56d-c5fc-4d33-9322-c93ef1cc9f19)

# Arquitectura en FlowFuse + Open Weather Map
Entrando en FlowFuse deseñamos a arquitectura usando:
> - Un nodo MQTT in que recibirá os mensaxes publicados no tópico e os reenviará pola arquitectura   
![image](https://github.com/user-attachments/assets/e3b2cfed-055b-43ae-95cf-350dbac99179)

> - Unha serie de nodos función que separarán os datos que nos interesan e reenviaran esa información polo resto da arquitectura  
![image](https://github.com/user-attachments/assets/4fa52ff9-2346-432b-b8a4-2d82f435b4c1)

> - Nodos Dashboard de gráficas nas que mostraremos o histórico de temperatura e CO2  
![image](https://github.com/user-attachments/assets/5758deff-84ad-4111-b3f0-c2e424b96eb4) 
![image](https://github.com/user-attachments/assets/96ac51ce-e466-4e65-a297-cf14646b006e)

> - Unha serie de nodos función que filtrarán os datos para enviar avisos cando se superen certos umbrais 
>![image](https://github.com/user-attachments/assets/a2e150e9-d0d2-49fb-8c57-27a4733fa043)  
Exemplo dunha función

> - Unha serie de nodos entre os que se destacan, un conmutador con dúas saídas dependendo se as véntanas están Abertas ou Cerradas, un nodo de Open Weather Map que nos devolve o tempo na nosa ubicación e un nodo filtro que nos indica se esta a chover na nosa ubicación. Todos estes nodos serven para establecer se as ventas deben estar abertas (Caso: Temperatura > umbral) ou cerradas (Caso 1: Temperatura > umbral && Tempo Choiva Caso 2: Temperatura < umbral)
> ![image](https://github.com/user-attachments/assets/ad201e9b-f1bf-4a97-aeb0-5eaef9eb31e8)

> - Contamos ademais cunha serie de botóns que nos permiten abrir e cerrar manualmente as ventas e encender e apagar os ventiladores, o que nos permite unha mellor interacción do usuario co sistema  
![image](https://github.com/user-attachments/assets/9e54b73c-8606-4526-92f9-70164b59c4b8)
![image](https://github.com/user-attachments/assets/b9660001-cd4b-4f7b-8d7b-75eea137370b)

> - Unha serie de nodos que nos permiten, e n caso de choiva e niveis elevados de Temperatura activar o sistema de ventilación para baixar a temperatura ambiente  
![image](https://github.com/user-attachments/assets/953731e4-2e7a-4aa3-9674-e95f551ee4c8)

> - Para rematar indicar que existe un nodo que nos permite coñecer o tempo actual na nosa ubicación que é actualizado periodicamente cada minuto  
![image](https://github.com/user-attachments/assets/d540909d-33ec-4a9b-b171-88934a164a26)

Para rematar aquí pódese comprobar a conexión de todos os nodos e toda a arquitectura xerada
![image](https://github.com/user-attachments/assets/79279d57-a21e-4814-8a7f-e1ffd362d44a)

# Dashboard 2.0

O noso Dashboard contara con 3 grupos, un destinado o histórico de CO2 e o estado dos ventiladores, outro destinado o histórico da temperatura e o estado das vétanas e un último que nos dirá o tempo actual.  
![image](https://github.com/user-attachments/assets/2a379354-5b7f-4743-8b5c-49150366c6ac)  
Este dashboard permítenos ademais abrir e cerrar as véntanas e encender e apagar os ventiladores de forma manual.
