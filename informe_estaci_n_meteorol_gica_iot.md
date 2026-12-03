# PROYECTO FINAL DE INTERNET DE LAS COSAS (IoT)
## Estación Meteorológica Inteligente con ESP32, Blynk y Telegram

---

**Presentado por:**  
Santiago García Arboleda

**Fecha:**  
Diciembre de 2026

---
*(Salto de página en Word)*

---

## 1. Introducción y Explicación del Proyecto

El presente proyecto consiste en el desarrollo de una **estación meteorológica IoT** utilizando la placa de desarrollo **ESP32** y el sensor digital **DHT11**. El objetivo principal es medir variables ambientales básicas como la temperatura (en grados Celsius y Fahrenheit), la humedad relativa y el índice de calor, permitiendo monitorear estos datos de forma remota a través de Internet.

Para lograr la conectividad y visualización, se integraron dos herramientas principales:
* **Blynk Cloud:** Permite observar las mediciones en tiempo real desde un panel de control (dashboard) accesible tanto desde el computador como desde el teléfono móvil.
* **Bot de Telegram:** Funciona como sistema de alertas automáticas, enviando notificaciones instantáneas al usuario según los rangos de temperatura registrados por el sensor.

---

## 2. Evidencias de Funcionamiento

### 2.1. Dashboard en Tiempo Real (Blynk)
En la siguiente captura se observa la interfaz configurada en Blynk Console mostrando los widgets con los valores en vivo de temperatura (°F y °C), humedad (%) e índice de calor.

> **[INSERTAR AQUÍ LA IMAGEN 1: Captura de pantalla de Blynk Console]**

---

### 2.2. Lecturas en el Monitor Serial (Arduino IDE)
A continuación, se muestra la salida de datos en el Monitor Serial a 115200 baudios, verificando la correcta lectura del sensor DHT11 y el cálculo del índice de calor antes de ser enviados a la nube.

> **[INSERTAR AQUÍ LA IMAGEN 4: Captura de pantalla de Arduino IDE y Monitor Serial]**

---

### 2.3. Alertas en Telegram y Montaje Físico
En las siguientes fotografías se evidencia el sistema funcionando en conjunto: el microcontrolador ESP32 conectado, el dashboard en ejecución y la recepción de alertas climáticas directamente en el bot de Telegram (`Botemp`).

> **[INSERTAR AQUÍ LA IMAGEN 2 o 3: Foto del montaje con el celular mostrando Telegram y la pantalla de Blynk]**

---

### 2.4. Historial y Gráficas (ThingSpeak)
*(Nota: Si tienes captura de ThingSpeak, pégala aquí; si no la usaste en la versión final, puedes borrar esta subsección antes de guardar el PDF).*

> **[ESPACIO OPCIONAL PARA CAPTURA DE THINGSPEAK]**

---

## 3. Código Fuente Limpio

A continuación se presenta el código implementado en el ESP32, omitiendo las credenciales privadas por seguridad:

```cpp
// Credenciales de Blynk (Reemplazar con tus datos reales de Blynk Cloud)
#define BLYNK_TEMPLATE_ID "TU_TEMPLATE_ID_BLYNK"
#define BLYNK_TEMPLATE_NAME "Estacion Meteorologica"
#define BLYNK_AUTH_TOKEN "TU_AUTH_TOKEN_BLYNK"

// Configuración del sensor DHT11
#define DHTPIN 14
#define DHTTYPE DHT11

// Credenciales del Bot de Telegram (Reemplazar con los datos de @BotFather y tu ID)
#define BOTtoken "TU_TOKEN_BOT_TELEGRAM"
#define TELEGRAM_CHAT_ID "TU_CHAT_ID_TELEGRAM"

#include "DHT.h"
#include <WiFi.h>
#include <BlynkSimpleEsp32.h>
#include <WiFiClientSecure.h>
#include <UniversalTelegramBot.h>
#include <ArduinoJson.h>

WiFiClientSecure client;
UniversalTelegramBot bot(BOTtoken, client);

// Credenciales de red Wi-Fi (Reemplazar con tu red)
const char* ssid = "TU_NOMBRE_RED_WIFI";
const char* password = "TU_CONTRASENA_WIFI";

DHT dht(DHTPIN, DHTTYPE);
BlynkTimer timer;

void setup() {
  Serial.begin(115200);

  dht.begin();
  Blynk.begin(BLYNK_AUTH_TOKEN, ssid, password);

  client.setCACert(TELEGRAM_CERTIFICATE_ROOT);
  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);

  Serial.println("Conectando a Wi-Fi...");

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.println(".");
  }

  Serial.println("\nConectado");
  Serial.print("Direccion IP: ");
  Serial.println(WiFi.localIP());

  timer.setInterval(2000L, enviarTemperatura);
}

void loop() {
  delay(2000); // Esperar entre mediciones

  Blynk.run();
  timer.run();
}

void enviarTemperatura() {
  float h = dht.readHumidity();         // Leer humedad
  float t = dht.readTemperature();      // Leer temperatura en Celsius
  float f = dht.readTemperature(true);  // Leer temperatura en Fahrenheit

  if (isnan(h) || isnan(t) || isnan(f)) {
    Serial.println(F("Falla leyendo temperatura del sensor DHT..."));
    return;
  }

  float hif = dht.computeHeatIndex(f, h);        // Calcular índice de calor en Fahrenheit
  float hic = dht.computeHeatIndex(t, h, false); // Calcular índice de calor en Celsius

  Serial.print(F("Humedad: ")); Serial.print(h); Serial.println("%");
  Serial.print(F("Temperatura en Celsius: ")); Serial.print(t); Serial.println("°C");
  Serial.print(F("Temperatura en Fahrenheit: ")); Serial.print(f); Serial.println("°F");
  
  Serial.print(F("Indice de calor Celsius: ")); Serial.print(hic); Serial.println(F("°C"));
  Serial.print(F("Indice de calor Fahrenheit: ")); Serial.print(hif); Serial.println(F("°F"));
  Serial.println("\n\n\n\n\n\n\n\n\n");

  // Envío de variables virtuales a Blynk
  Blynk.virtualWrite(V0, t);
  Blynk.virtualWrite(V1, f);
  Blynk.virtualWrite(V2, h);
  Blynk.virtualWrite(V3, hic);
  Blynk.virtualWrite(V4, hif);

  // Alertas automáticas por Telegram según rango de temperatura
  if (t >= 35) {
    bot.sendMessage(TELEGRAM_CHAT_ID, "Temperatura alta... mayor a 35 °C", "");
  } else if (t < 35 && t >= 25) {
    bot.sendMessage(TELEGRAM_CHAT_ID, "Temperatura media...", "");
  } else {
    bot.sendMessage(TELEGRAM_CHAT_ID, "Temperatura baja...", "");
  }
}
```

---

## 4. Conclusión

La implementación de esta estación meteorológica permitió comprender de forma práctica cómo se comunican los dispositivos físicos con plataformas en la nube mediante el protocolo Wi-Fi. La integración del ESP32 con el sensor DHT11 demostró ser una solución económica y eficiente para la captura de datos ambientales, mientras que el uso combinado de Blynk y Telegram facilitó tanto la visualización gráfica en tiempo real como la recepción oportuna de alertas automáticas ante variaciones de temperatura.