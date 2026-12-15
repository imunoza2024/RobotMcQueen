# RobotMcQueen
**Objetivo**

El objetivo es recorrer el circuito siguiendo la línea negra lo más rápido posible sin salirse, o en caso de que se salga, poder encontrar la línea en menos de 5 segundos. Mientras tenga localizada la línea, el led estará en verde y si la pierde, cambiará a rojo. 

Además, debe detenerse a una distancia de entre 5 y 8 cm de la caja, colocada en un punto específico del circuito para finalizar la vuelta. También debe comunicar en tiempo real mediante unas trazas establecidas el control del coche.

<img width="1344" height="756" alt="WhatsApp Image 2026-12-15 at 13 31 08" src="https://github.com/user-attachments/assets/a8569c2a-6f04-4c76-a600-0e14e1656413" />


**Arquitectura**

El Arduino UNO controla el coche y actúa como enlace con el ESP32 que envía comandos cortos por el puerto serie para que este los publique en formato JSON en el servidor MQTT.

**Sigue líneas**

El coche usa un control PD sobre la posición de la línea, con la velocidad adaptada a la curva y un giro fuerte cuando la línea se escapa. Todo se ejecuta continuamente en tareaControl.

*Posición de la línea*

Los infrarrojos calculan valores entre 0 y 1023 que corresponden a blanco y negro respectivamente. 

Para calcular la posición se hace la media:

    posicion = (derecho – izquierdo) / (izquierdo + medio + derecho)

Así, el resultado, podrá de varias desde -1 (línea a la izquierda) a +1 (línea a la derecha).

*Control PD*

    correccion = KP * error + KD * derivada
    
  • La parte P gira más cuanto más lejos está la línea del centro.
  
  • La parte D reacciona a lo rápido que se mueve la línea: se adelanta en las curvas y amortigua las oscilaciones.
  
  • La derivada se calcula por segundo usando micros().
  
  • Al recuperar la línea después de una búsqueda, la derivada se pone a 0 para evitar un tirón.

La rueda izquierda recibe velocidadBase + correccion y la derecha velocidadBase - correccion.

*Velocidad adaptativa*

Cuanto mayor es el error, más lento va el coche. Así va rápido en las rectas (BASE) y frena al entrar en las curvas (hasta V_MIN):

    velocidadBase = BASE - (BASE - V_MIN) * intensidad

*Giro fuerte*

Si el sensor central ya no ve la línea y solo la ve uno lateral, o si el error supera ERROR_GIRO_FUERTE, la línea se está escapando. En ese caso el coche gira sobre sí mismo, es decir, la rueda de fuera a 255 hacia delante y la de dentro a 255 hacia atrás. 

*Búsqueda de la línea*

Si ningún sensor ve la línea:

    • El LED se pone rojo y se envían LINE_LOST e INIT_LINE_SEARCH.
    
    • El coche gira sobre sí mismo hacia el último lado por el que se escapó la línea, a velocidad 120.
    
    • Si la encuentra antes de 5 s, envía STOP_LINE_SEARCH y LINE_FOUND y sigue con el control normal.
    
    • Si no la encuentra en 5 s, se para.
    
*Frenar y parar ante el obstáculo*

A menos de DIST_FRENADO, la velocidad máxima baja poco a poco. Cuando la distancia llega a DIST_PARADA , el coche para. Puede que recorra más distancia debido a la inercia, y acabará de frenar entre los 5 y 8 cm.
Añadir FreeRTOS.

A cada tarea le damos una prioridad distinta, se comunican con una cola, un mutex y un semáforo. El planificador arranca solo al terminar setup() y el loop() queda vacío.

*Tareas*

<img width="1152" height="864" alt="WhatsApp Image 2026-12-15 at 14 00 48" src="https://github.com/user-attachments/assets/fc86c543-243e-40bd-ba0f-47b3faeafd19" />


El control tiene la prioridad más baja porque es la única tarea que nunca para, tiene que corregir miles de veces por segundo. Si tuviera la prioridad más alta, ocuparía siempre la CPU y las otras dos no llegarían a ejecutarse. Las otras dos tareas son muy cortas, cuando les toca, interrumpen el control ejecutan lo que necesiten y le devuelven la CPU.

**Mecanismos de comunicación entre tareas**

<img width="1344" height="756" alt="WhatsApp Image 2026-12-15 at 16 17 28" src="https://github.com/user-attachments/assets/dc105238-03d2-4ae6-9f3f-8e224f9de2e4" />


**Funciones**

<img width="864" height="1152" alt="WhatsApp Image 2026-12-15 at 16 20 57" src="https://github.com/user-attachments/assets/a5146b2c-d7d2-440d-b1e8-9406c68704b5" />
