# RobotMcQueen

## Objetivo

El objetivo es recorrer el circuito siguiendo la línea negra lo más rápido posible sin salirse, o en caso de que se salga, poder encontrar la línea en menos de 5 segundos. Mientras tenga localizada la línea, el led estará en verde y si la pierde, cambiará a rojo. 

Además, debe detenerse a una distancia de entre 5 y 8 cm de la caja, colocada en un punto específico del circuito para finalizar la vuelta. También debe comunicar en tiempo real mediante unas trazas establecidas el control del coche.

<img width="1344" height="756" alt="WhatsApp Image 2026-12-15 at 13 31 08" src="https://github.com/user-attachments/assets/a8569c2a-6f04-4c76-a600-0e14e1656413" />

*Imagen generada con IA*


## Arquitectura

El Arduino UNO controla el coche y envía comandos cortos por el puerto serie al ESP32, que los publica en formato JSON en el servidor MQTT.

## Sigue líneas

El coche usa un control PD sobre la posición de la línea, con la velocidad adaptada a la curva y un giro fuerte cuando la línea se escapa. Todo se ejecuta continuamente en la tarea `control_task`.

### Posición de la línea

Los infrarrojos dan valores entre 0 y 1023 que corresponden a blanco y negro respectivamente. En el suelo del circuito medimos valores de entre 150 y 400 y sobre la línea unos 950, así que consideramos que un sensor ve la línea cuando supera 650 (`LINE_THRESHOLD`).

Para calcular la posición se hace la media:

    position = (derecho – izquierdo) / (izquierdo + medio + derecho)

Así, el resultado, podrá variar desde -1 (línea a la izquierda) a +1 (línea a la derecha).

Con el coche centrado, los sensores laterales no leen exactamente igual, así que la posición no da 0 sino -0,12 (`CENTER`). Por eso el error es:

    error = position - CENTER

### Control PD

    correction = KP * error + KD * derivative
    
  • La parte P (`KP` = 150) gira más cuanto más lejos está la línea del centro.
  
  • La parte D (`KD` = 3,5) reacciona a lo rápido que se mueve la línea: se adelanta en las curvas y amortigua las oscilaciones.
  
  • La derivada se calcula por segundo usando `micros()` y se suaviza con un filtro (`D_FILTER` = 0,2) para que el ruido de los sensores no provoque tirones.
  
  • Al recuperar la línea después de una búsqueda, la derivada se pone a 0 para evitar un tirón.

La rueda izquierda recibe `base_speed + correction` y la derecha `base_speed - correction`.

No usamos la parte integral (I) porque sirve para corregir errores que se mantienen en el tiempo, y en este circuito el error cambia de signo continuamente al pasar de una curva a otra. La integral acumularía error y provocaría oscilaciones, así que un PD es suficiente y más sencillo de ajustar.

### Velocidad adaptativa

Cuanto mayor es el error, más lento va el coche. Así va rápido en las rectas (`BASE` = 200) y frena al entrar en las curvas (hasta `MIN_SPEED` = 80):

    intensity = |error| / 0.8  (como máximo 1)
    base_speed = BASE - (BASE - MIN_SPEED) * intensity

### Giro fuerte

Si el sensor central ya no ve la línea y solo la ve uno de los laterales, o si el error supera `SHARP_TURN_ERROR` (0,6), significa que la línea se está escapando, como por ejemplo en las curvas cerradas. En ese caso el coche deja de usar el control PD y hace un giro más fuerte, la rueda exterior va hacia delante a `SHARP_TURN_SPEED` 180 y la interior va hacia atrás, a un 10 % de esa velocidad,`SHARP_TURN_BRAKE` = 0,1. Así el coche gira haciendo forma de arco mientras sigue avanzando.

### Búsqueda de la línea

Si ningún sensor ve la línea:

• El LED se pone rojo y se envían `LINE_LOST` e `INIT_LINE_SEARCH`.

• El coche gira sobre sí mismo hacia el último lado por el que se escapó la línea, a velocidad 120 (`SEARCH_SPEED`).

• Si la encuentra antes de 5 s, envía `STOP_LINE_SEARCH` y `LINE_FOUND` y sigue con el control normal.

• Si no la encuentra en 5 s, se para.

https://github.com/user-attachments/assets/28a2839a-6b82-4bad-896e-55e884adf609

*El coche pierde la línea, el LED cambia a rojo, gira hacia el último lado por el que se escapó y, al encontrarla, vuelve a verde y sigue el recorrido.*

    
### Frenar y parar ante el obstáculo

A menos de 25 cm (`BRAKE_DIST`), la velocidad máxima baja poco a poco hasta 70 (`APPROACH_SPEED`). Cuando la distancia llega a 13,5 cm (`STOP_DIST`), el coche para. Puede que recorra más distancia debido a la inercia, y acabará de frenar entre los 5 y 8 cm.

<img width="699" height="651" alt="image" src="https://github.com/user-attachments/assets/0c6d0a22-02c7-44a9-b964-59d6676f7620" />

*Distancia final entre el coche y la caja al terminar la vuelta.*

## FreeRTOS

El programa del Arduino se divide en tres tareas, cada una con una prioridad distinta. Para comunicarse usan una cola de eventos y dos variables compartidas. El planificador arranca solo al terminar `setup()` y el `loop()` queda vacío.

### Tareas

| Tarea | Prioridad | Qué hace | Cuándo se ejecuta |
| :--- | :--- | :--- | :--- |
| `ultrasound_task` | 3 (alta) | Mide la distancia con el ultrasonido y se queda con la mediana de las 3 últimas medidas. | Cada 60 ms; entre medida y medida se duerme con `vTaskDelay`. |
| `comm_task` | 2 (media) | Espera el `READY` del ESP32 y después envía por el puerto serie los eventos que le llegan por la cola. | Solo cuando hay un evento; mientras tanto está bloqueada esperando en la cola. |
| `control_task` | 1 (baja) | Lee los sensores infrarrojos, calcula el PD, hace el giro fuerte, la búsqueda de la línea, la parada final y el LED. | Continuamente, sin pausa. |

El control tiene la prioridad más baja porque es la única tarea que nunca para, tiene que corregir miles de veces por segundo. Si tuviera la prioridad más alta, ocuparía siempre la CPU y las otras dos no llegarían a ejecutarse. Las otras dos tareas son muy cortas, cuando les toca, interrumpen el control ejecutan lo que necesiten y le devuelven la CPU.

### Mecanismos de comunicación entre tareas

| Mecanismo | Entre qué tareas | Para qué | Cómo se protege |
| :--- | :--- | :--- | :--- |
| Cola `event_queue` (8 eventos) | `control_task` → `comm_task` | Pasar los avisos (`START`, `LOST`, `END`...) para enviarlos al ESP32. | La cola de FreeRTOS ya es segura entre tareas. El control mete eventos sin esperar y la comunicación espera bloqueada hasta que llega uno. |
| Variable `distance` (`volatile float`) | `ultrasound_task` → `control_task` | Compartir la última distancia medida. | Se lee y se escribe con las interrupciones desactivadas (`noInterrupts()`), porque un `float` ocupa 4 bytes y no se copia de una vez. |
| Variable `esp_ready` (`volatile bool`) | `comm_task` → `control_task` | Avisar de que el ESP32 está conectado y el coche puede arrancar. | Ocupa 1 byte y solo la escribe una tarea, así que no necesita protección. |

### Funciones

| Función | Qué hace |
| :--- | :--- |
| `set_motors()` | Mueve los dos motores: el signo indica el sentido y el valor la velocidad (de -255 a 255). |
| `stop_motors()` | Para los dos motores. |
| `trigger_ultrasound()` | Envía el pulso de 10 µs que hace disparar el ultrasonido. |
| `median3()` | Devuelve la mediana de tres valores para descartar lecturas erróneas. |
| `read_distance()` | Lee la distancia compartida de forma segura. |
| `notify()` | Mete un evento en la cola para que lo envíe la tarea de comunicación. |
| `line_detected()` | Indica si algún sensor ve la línea. |
| `update_led()` | Pone el LED en verde si algún sensor ve la línea y en rojo si no. |

## Comunicación ESP32 y MQTT

El ESP32 es un microcontrolador con WiFi integrado. Como el Arduino UNO no puede conectarse a internet, utilizamos el ESP32 para que reciba por el puerto serie los eventos del Arduino y los publique en el servidor MQTT. MQTT es un sistema de mensajería ligero que está pensado para dispositivos IoT. En él, los dispositivos publican mensajes en un topic y cualquiera que esté suscrito a ese topic los recibe en tiempo real. En nuestro caso, el topic es `/SETR/2026/5/`.

El ESP32 se conecta a la WiFi, al Arduino y al servidor MQTT:
* WiFi: partimos del ejemplo `eduroam.ino` del repositorio proporcionado en el enunciado. Para poder conectarlo hacen falta el usuario y contraseña de la universidad, así que guardamos esas credenciales en un archivo aparte llamado `secrets.h` que no se subirá al repositorio.
* Arduino: el ESP32 tiene varios puertos serie. Usamos Serial, por USB, para ver mensajes de depuración en el Monitor Serie y Serial2, en los pines 33 y 4 a 9600 baudios para comunicarse con el Arduino. Para esta parte nos basamos en el ejemplo proporcionado de `SerialESP.ino`.
* Servidor MQTT: usamos la librería Adafruit MQTT para conectarnos al servidor de la asignatura (`193.147.79.117`, puerto `21883`) y publicar los mensajes.

### Sincronización al arrancar

Según las especificaciones del enunciado el coche no empieza la vuelta hasta que el ESP32 confirme que está conectado al WiFi y al servidor MQTT.

El ESP32 no envía nada al Arduino mientras se está conectando, solo cuando ya tiene WiFi y MQTT empieza a mandarle el mensaje `{READY}` por el puerto serie, una vez cada segundo. Se repite cada segundo porque si solo se enviara una vez, el Arduino podría perderlo si todavía no estuviera preparado para leer. En cuanto el ESP32 recibe `START`, deja de enviarlo.

Mientras, el Arduino tiene los motores parados. La tarea de comunicación lee lo que llega por el puerto hasta encontrar la palabra `READY`. Después, avisa a la tarea de control, que arranca el coche y envía `START`. Al recibirlo, el ESP32 publica `START_LAP` y empieza a contar el tiempo de vuelta.

Así, nos aseguramos de que cuando el coche empieza a moverse todos los mensajes de la vuelta llegan al servidor.

<img width="302" height="206" alt="image" src="https://github.com/user-attachments/assets/259ad74e-678d-4f6a-997c-cc54e9efe053" />

*Monitor Serie del ESP32 al arrancar: se conecta al WiFi y al servidor MQTT y, después, empieza a enviar `{READY}` al Arduino.*

### Mensajes JSON

En el enunciado se definen cinco mensajes obligatorios (`START_LAP`, `END_LAP`, `OBSTACLE_DETECTED`, `LINE_LOST` y `PING`) y cuatro opcionales (`INIT_LINE_SEARCH`, `STOP_LINE_SEARCH`, `LINE_FOUND` y `VISIBLE_LINE`). Nuestro robot tiene implementados todos ellos y cada uno se envía cuando ocurre el evento correspondiente: por ejemplo, `LINE_LOST` solo cuando el coche pierde la línea y `OBSTACLE_DETECTED` al detectar la caja final. 

Como todos comparten los mismos campos (`team_name`, `id` y `action`), en lugar de escribir cada JSON a mano hemos decidido crear tres funciones que lo montan a partir de la acción: una para los mensajes sin valor, otra para los que llevan un número entero (`time`, `distance`) y otra para el decimal (`value`). De esta manera, el formato está escrito en un único sitio por lo que se evitan errores de comillas o llaves.

Un mensaje de estado tiene la forma: 

<img width="846" height="27" alt="image" src="https://github.com/user-attachments/assets/5155363b-de96-4b4b-81c1-7deedbcdf03d" />

<img width="846" height="27" alt="image" src="https://github.com/user-attachments/assets/0821a184-a6e2-41e2-9eb2-b15baa836491" />

<img width="843" height="47" alt="image" src="https://github.com/user-attachments/assets/52b39b35-5ab8-4266-b416-e176e90cb2a9" />

<img width="844" height="29" alt="image" src="https://github.com/user-attachments/assets/bbecdab6-2ced-4ad5-8b3d-9ede04477af4" />

<img width="844" height="23" alt="image" src="https://github.com/user-attachments/assets/5b83b749-f18b-4c4b-8e93-7515d1a8e8fa" />

*Ejemplo de mensajes recibidos en el topic `/SETR/2026/5/` con `mosquitto_sub`.*

### Comunicación entre el Arduino y el ESP32

El Arduino no envía los mensajes en formato JSON, sino palabras por el puerto serie. Se hace así porque la comunicación a 9600 baudios es lenta y el Arduino UNO tiene muy poca memoria, así que es el ESP32 el que se encarga de montar los mensajes completos.

Cuando ocurre algo en el coche la tarea de control lo guarda en una cola y la tarea de comunicación lo envía al ESP32 como una línea de texto. El ESP32 lee cada línea completa, le quita los espacios y saltos de línea del final y la traduce al mensaje MQTT que le corresponde.

| Mensaje del Arduino | Mensaje MQTT publicado | Medida |
|---|---|---|
| `START` | `START_LAP` | — |
| `LOST` | `LINE_LOST` | — |
| `SEARCH_INIT` | `INIT_LINE_SEARCH` | — |
| `SEARCH_STOP` | `STOP_LINE_SEARCH` | — |
| `FOUND` | `LINE_FOUND` | — |
| `OBS X` | `OBSTACLE_DETECTED` | `distance` (cm) |
| `END` | `END_LAP` | `time` (ms) |
| `VIS XX.X` | `VISIBLE_LINE` | `value` (%) |

En los mensajes que llevan un número, como `OBS` y `VIS`, el ESP32 separa la palabra del valor y lo añade al JSON. En cuanto al tiempo de `END_LAP` no lo envía el Arduino sino que lo calcula el ESP32 desde que recibe el `START` hasta que recibe el `END`.

### Mensaje PING

El ESP32 es el que genera el mensaje PING cada 4 segundos, así el Arduino puede dedicarse por completo a seguir la línea. El ESP32 empieza a contar el tiempo cuando publica el `START_LAP`, envía el primer PING con time = 0 y después uno cada 4000 ms, hasta que recibe el aviso de fin de vuelta del Arduino.

## Resultados

Tras ajustar los parámetros en el circuito, nuestra mejor vuelta fue:

| Medida | Resultado |
|---|---|
| Tiempo de vuelta | 10,259 s |
| Distancia de parada a la caja | 5 cm |
| Línea visible durante la vuelta | 96,30 % |

El coche completa el circuito y se detiene dentro del margen de 5 a 8 cm que pide el enunciado. En la zona de curvas pronunciadas llega a perder la línea durante algún instante, pero la recupera enseguida gracias a la búsqueda, por lo que la vuelta no se interrumpe.

<img width="844" height="410" alt="image" src="https://github.com/user-attachments/assets/af70236e-5a55-477b-a911-e249ea22c31d" />

*Mensajes recibidos en el topic `/SETR/2026/5/` durante una vuelta.*

https://github.com/user-attachments/assets/180d509e-0942-40bb-b192-0f1b4d88cfac

## Problemas y soluciones

| Problema | Solución |
|---|---|
| El código no se subía al Arduino ("not in sync"). | El switch S1 de la placa tiene que estar en *upload* para programar y en *cam* para que el Arduino se comunique con el ESP32. También tuvimos que cambiar un cable USB defectuoso. |
| Las credenciales de eduroam no pueden estar en el código. | Las guardamos en `secrets.h`, un archivo aparte que no se publica. |
| El ESP32 no se conectaba a MQTT ("Connection refused"). | La IP del servidor había cambiado de `193.147.79.118` a `193.147.79.117`. |
| El coche se salía en las curvas aunque los sensores funcionaban. | Los umbrales estaban calibrados sobre la mesa y en el suelo del circuito los valores eran mucho más altos. Volvimos a medir y ajustamos el umbral a 650 y el centro a -0,12. |
| El coche oscilaba en la curva en S y perdía la línea. | En el giro fuerte la rueda interior iba a tope hacia atrás y el coche pivotaba. Bajamos la velocidad del giro a 180 y la rueda interior a -18 para que gire en arco; el tiempo de vuelta bajó de unos 12 s a unos 10 s. |
| Al subir la velocidad base, el coche iba más lento. | Ganaba tiempo en las rectas pero oscilaba y perdía mucho más en las curvas. Nos quedamos con una velocidad base de 200 y una mínima de 80 en curvas. |

## Cómo ejecutarlo

1. Crear el archivo `secrets.h` junto al código del ESP32 con las credenciales de eduroam (`EAP_IDENTITY`, `EAP_USERNAME` y `EAP_PASSWORD`).
2. Subir el código del ESP32 seleccionando la placa **AI Thinker ESP32-CAM** (se puede subir con el switch S1 en cualquier posición).
3. Con el switch S1 en *upload*, subir el código del Arduino seleccionando la placa **Arduino UNO**.
4. Poner el switch S1 en *cam* para que las dos placas se comuniquen.
 
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-19 at 12 55 41" src="https://github.com/user-attachments/assets/0a7946a1-a370-4b17-a835-27b26cd28e47" />
   
   *Switch S1 de la placa: posición upload para programar el Arduino y cam para que se comunique con el ESP32.*

5. Suscribirse al topic para ver los mensajes:

   ```
   mosquitto_sub -v -h 193.147.79.117 -p 21883 -t /SETR/2026/5/
   ```
    
6. Colocar el coche sobre la línea con la batería cargada y encenderlo. Cuando el ESP32 se conecta, el coche arranca solo y se publica `START_LAP`.

## Conclusiones

Hemos conseguido que el robot complete el circuito siguiendo la línea, recupere la línea cuando la pierde y se detenga a la distancia que pide el enunciado, comunicando en todo momento lo que ocurre mediante MQTT.

Usar FreeRTOS nos permite separar el programa en tareas independientes, cada una con su prioridad. El ultrasonido mide la distancia de forma periódica, el control sigue la línea sin pausa y la comunicación solo trabaja cuando hay algún evento. Esto hace el código más ordenado y evita que una parte bloquee a las demás.

Repartir el trabajo entre el Arduino y el ESP32 también ha sido muy importante, el Arduino se dedica solo a controlar el coche y el ESP32 se encarga de la conexión WiFi, de montar los mensajes y de controlar el tiempo de la vuelta.

Por último, hemos comprobado que lo que funciona en la teoría no siempre funciona en el circuito real. Diferentes factores como el tipo de suelo, la batería o la inercia del coche nos hicieron calibrar los sensores y ajustar los parámetros probando una y otra vez.
