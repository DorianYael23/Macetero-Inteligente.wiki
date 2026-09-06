## Componentes de Software

Esta sección describe las tecnologías de software utilizadas para desarrollar el Macetero Inteligente IoT.

### Firmware (C++ / Arduino IDE)

<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/8/87/Arduino_Logo.svg" width="200" alt="Arduino Logo">
</p>

> Descripción: Entorno de desarrollo y lenguaje principal para programar la lógica del microcontrolador del sistema.

C++ es un lenguaje de programación de propósito general, optimizado en este caso mediante el framework de Arduino para sistemas embebidos. Permite la manipulación directa de hardware con bajo consumo de recursos de memoria y energía.

**Función en el Macetero Inteligente**
Se encarga de operar la Capa Edge. Evalúa localmente las lecturas de los sensores usando una Máquina de Estados Finitos (FSM), renderiza la interfaz gráfica en la pantalla OLED (usando la directiva `PROGMEM`) y empaqueta los datos con `ArduinoJson` para publicarlos vía Wi-Fi.

---

### ThingsBoard CE

<p align="center">
  <img src="https://thingsboard.io/_astro/thingsboard_blue.g8OvSwoQ_Z2yAps.svg" width="300" alt="ThingsBoard Logo">
</p>

> Descripción: Plataforma IoT de código abierto para la recolección, procesamiento, visualización y gestión de dispositivos.

ThingsBoard es un motor de IoT robusto que soporta protocolos estándar como MQTT y HTTP. Actúa como el centro neurálgico que enruta la comunicación entre el hardware físico y las aplicaciones de los usuarios.

**Función en el Macetero Inteligente**
Funciona como el Broker MQTT central alojado en el servidor Ubuntu. Autentica al ESP32, recibe su telemetría por eventos y genera automáticamente una API REST para que el frontend móvil consulte la información procesada.

```text
ESP32
  |
  | MQTT Publish (Sube la humedad/temperatura)
  V
ThingsBoard
  |
  | HTTP GET (Pide los datos recientes)
  V
App Móvil
```

### PostgreSQL

<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/2/29/Postgresql_elephant.svg" width="150" alt="PostgreSQL Logo">
</p>

> Descripción: Sistema de base de datos relacional de objetos de código abierto avanzado y escalable.

PostgreSQL es un gestor de bases de datos conocido por su fiabilidad, integridad de datos y rendimiento en arquitecturas de servidores Linux para aplicaciones en la nube.

**Función en el Macetero Inteligente**
Trabaja de manera invisible en el backend apoyando a ThingsBoard. Almacena de forma persistente todo el historial de las series de tiempo de los sensores y gestiona las credenciales de seguridad de los dispositivos.

---

### React Native & Expo

<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/a/a7/React-icon.svg" width="150" alt="React Native Logo">
</p>

> Descripción: Framework para construir aplicaciones móviles nativas de manera ágil utilizando JavaScript y React.

React Native permite compilar interfaces de usuario nativas para iOS y Android desde una misma base de código. Expo proporciona un conjunto de herramientas y servicios para acelerar el desarrollo de este tipo de proyectos.

**Función en el Macetero Inteligente**
Es la Capa Cliente (Frontend). Utiliza la librería `Axios` para conectarse a la API de ThingsBoard, mostrando la telemetría en tarjetas visuales (con `MaterialCommunityIcons`) y enviando la petición HTTP de regreso para activar la bomba de agua remotamente.