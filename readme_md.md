# 🌦️ Estación Meteorológica IoT con ESP32

Proyecto final de Internet de las Cosas (IoT) desarrollado por **Santiago García Arboleda**. Consiste en una estación meteorológica capaz de medir temperatura, humedad e índice de calor en tiempo real, visualizar los datos en un dashboard web/móvil y enviar alertas automáticas mediante un bot de Telegram.

---

## 🛠️ Componentes Utilizados

* **Microcontrolador:** ESP32 (DOIT ESP32 DEVKIT V1)
* **Sensor:** DHT11 (Temperatura y Humedad relativa)
* **Plataforma IoT:** Blynk Cloud (Visualización en tiempo real)
* **Mensajería y Alertas:** Bot de Telegram (`UniversalTelegramBot`)
* **Entorno de desarrollo:** Arduino IDE

---

## ⚙️ Funcionamiento del Sistema

1. **Lectura de datos:** El sensor DHT11 conectado al pin `GPIO 14` del ESP32 toma lecturas periódicas de temperatura (en °C y °F) y humedad relativa (%).
2. **Cálculo de Índice de Calor:** A partir de la temperatura y la humedad, el microcontrolador calcula la sensación térmica (Heat Index).
3. **Monitoreo en Blynk:** Los valores se envían a través de Wi-Fi a los pines virtuales (`V0` a `V4`) de Blynk Console para visualizarse en tiempo real.
4. **Alertas en Telegram:** El sistema evalúa los rangos de temperatura y envía notificaciones automáticas al chat configurado cuando detecta cambios o supera los umbrales establecidos.

---

## 📚 Librerías Necesarias

Para compilar este proyecto en Arduino IDE, asegúrate de instalar las siguientes librerías desde el Gestor de Librerías:

* `DHT sensor library` (by Adafruit)
* `Adafruit Unified Sensor`
* `Blynk` (by Volodymyr Shymanskyy)
* `UniversalTelegramBot` (by Brian Lough)
* `ArduinoJson`

---

## 🚀 Cómo Usar el Código

1. Descarga o clona este repositorio.
2. Abre el archivo `estacion_meteorologica.ino` en **Arduino IDE**.
3. Reemplaza los valores de ejemplo (placeholders) con tus propias credenciales:
   ```cpp
   #define BLYNK_TEMPLATE_ID "TU_TEMPLATE_ID_BLYNK"
   #define BLYNK_AUTH_TOKEN "TU_AUTH_TOKEN_BLYNK"
   #define BOTtoken "TU_TOKEN_BOT_TELEGRAM"
   #define TELEGRAM_CHAT_ID "TU_CHAT_ID_TELEGRAM"
   const char* ssid = "TU_NOMBRE_RED_WIFI";
   const char* password = "TU_CONTRASENA_WIFI";
   ```
4. Selecciona tu placa **DOIT ESP32 DEVKIT V1** y el puerto COM correspondiente.
5. Sube el código y abre el **Monitor Serial** a `115200 baudios` para verificar la conexión.

---

## 👤 Autor

* **Santiago García Arboleda**