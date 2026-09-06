# COMPONENTES DE HARDWARE
Esta sección describe los sistemas físicos implementadas en el proyecto.
# ESP 32
<img width="860" height="538" alt="image" src="https://github.com/user-attachments/assets/be3171dd-ff7f-44b5-938b-38a754046612" />

## DESCRIPCIÓN
Un ESP32 es una serie de microcontroladores de sistema en chip de bajo costo y bajo consumo con Wi-Fi integrado y Bluetooth de modo dual. Se encarga de la comunicación con los sensores que recolectarán la información y un servidor que almacenará los datos de dichos sensores. 

## FUNCIÓN DENTRO DEL MACETERO INTELIGENTE
Es el cerebro del sistema. Lee los sensores, procesa los datos, ejecuta la máquina de estados, se comunica con ThingsBoard mediante MQTT y controla la bomba de agua.

# Sensor BME680
<img width="750" height="750" alt="image" src="https://github.com/user-attachments/assets/bc36768c-54cb-498e-8f1d-8c583c0c073e" />

## DESCRIPCIÓN
Sensor ambiental que permite medir temperatura, humedad relativa, presión atmosférica y calidad del aire mediante su sensor de gases.

## FUNCIÓN DENTRO DEL MACETERO INTELIGENTE
Obtiene las condiciones ambientales alrededor de la planta. Se comunica con el ESP32 mediante el bus I2C.

# Pantalla OLED
<img width="640" height="640" alt="image" src="https://github.com/user-attachments/assets/9395874b-c2f1-4fcb-b1fd-731c8e5faf91" />

## DESCRIPCIÓN
Pantalla compacta de bajo consumo que permite mostrar información mediante gráficos y texto.

## FUNCIÓN DENTRO DEL MACETERO INTELIGENTE
Proporciona una interfaz local para visualizar temperatura, humedad ambiental, calidad del aire y el estado de salud de la planta mediante las caritas almacenadas en la memoria del ESP32.

# Sensor de humedad de suelo FC-28 / YL-69
<img width="500" height="499" alt="image" src="https://github.com/user-attachments/assets/62fa6e36-d789-47d5-b747-f8ffec4a7fa6" />

## DESCRIPCIÓN
Sensor utilizado para determinar el nivel de humedad presente en la tierra.

## FUNCIÓN DENTRO DEL MACETERO INTELIGENTE
Permite conocer si la planta necesita agua. Su lectura será utilizada por el ESP32 para determinar estados como “Sediento” y activar o permitir el riego.

# Relé
<img width="640" height="427" alt="image" src="https://github.com/user-attachments/assets/840e6894-921a-4b37-bd6d-fcd325fc424a" />

## DESCRIPCIÓN
Módulo electromecánico que funciona como un interruptor controlado eléctricamente por el ESP32.

## FUNCIÓN DENTRO DEL MACETERO INTELIGENTE
Permite que el ESP32 controle de manera segura el encendido y apagado de la bomba de agua, aislando el circuito de control del circuito de potencia.

# Bomba de agua sumergible de 5 V
<img width="560" height="560" alt="image" src="https://github.com/user-attachments/assets/4031cd8f-c936-42ad-9a3f-b7a1acee3fa1" />

## DESCRIPCIÓN
Pequeña bomba eléctrica diseñada para impulsar agua.

## FUNCIÓN DENTRO DEL MACETERO INTELIGENTE
Es el actuador del sistema. Cuando se recibe una orden de riego, el ESP32 activa el relé y la bomba suministra agua a la planta.

# Fuente de alimentación
<img width="860" height="860" alt="image" src="https://github.com/user-attachments/assets/820c317d-c41f-498c-abc4-ed41f79e86dd" />

## DESCRIPCIÓN
Dispositivo encargado de proporcionar el voltaje y corriente necesarios para los componentes.

## FUNCIÓN DENTRO DEL MACETERO INTELIGENTE
Alimenta el ESP32, sensores, pantalla y, según la configuración, el circuito de la bomba.


