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
