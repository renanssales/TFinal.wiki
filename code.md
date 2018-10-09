#include <ESP8266WiFi.h>  //essa biblioteca já vem com a IDE. Portanto, não é preciso baixar nenhuma biblioteca adicional
#include "DHT.h"
#define DHTPIN 5
#define DHTTYPE DHT11

//defines
#define SSID_REDE     " NTL_05683"  //coloque aqui o nome da rede que se deseja conectar
#define SENHA_REDE    " te15be45 "  //coloque aqui a senha da rede que se deseja conectar
#define INTERVALO_ENVIO_THINGSPEAK  30000  //intervalo entre envios de dados ao ThingSpeak (em ms)


WiFiClient client;
DHT dht(DHTPIN, DHTTYPE);

//Definir o SSID da rede WiFi
const char* ssid = "BIO EXTRATUS";
//Definir a senha da rede WiFi
const char* password = "campidelles";

//Colocar a API Key para escrita neste campo
//Ela é fornecida no canal que foi criado na aba API Keys
String apiKey = "K00II70G8UVE6ZI9";
const char* server = "api.thingspeak.com";


void setup() {
  //Configuração da UART
  Serial.begin(9600);
  //Inicia o WiFi
  WiFi.begin(ssid, password);

  //Espera a conexão no router
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  dht.begin();

  //Logs na porta serial
  Serial.println("");
  Serial.print("Conectado na rede ");
  Serial.println(ssid);
  Serial.print("IP: ");
  Serial.println(WiFi.localIP());
}

void loop() {

  //Espera 20 segundos para fazer a leitura
  delay(20000);
  //Leitura de umidade
  float umidade = dht.readHumidity();
  //Leitura de temperatura
  float temperatura = dht.readTemperature();

  int ValorADC;
  float UmidadePercentual;

  ValorADC = analogRead(0);   //978 -> 3,3V
  Serial.print("Leitura ADC: ");
  Serial.println(ValorADC);


  UmidadePercentual = 100 * ((978 - (float)ValorADC) / 978);
  Serial.print("Umidade do Solo:  ");
  Serial.print(UmidadePercentual);
  Serial.println("%");



  //Se não for um numero retorna erro de leitura
  if (isnan(umidade) || isnan(temperatura)) {
    Serial.println("Erro ao ler o sensor!");
    return;
  }

  //Inicia um client TCP para o envio dos dados
  if (client.connect(server, 80)) {
    String postStr = apiKey;
    postStr += "&amp;field1=";
    postStr += String(temperatura);
    postStr += "&amp;field2=";
    postStr += String(umidade);
    postStr += "&amp;field3=";
    postStr += String(ValorADC);
    postStr += "&amp;field4=";
    postStr += String(UmidadePercentual);
    postStr += "\r\n\r\n";

    client.print("POST /update HTTP/1.1\n");
    client.print("Host: api.thingspeak.com\n");
    client.print("Connection: close\n");
    client.print("X-THINGSPEAKAPIKEY: " + apiKey + "\n");
    client.print("Content-Type: application/x-www-form-urlencoded\n");
    client.print("Content-Length: ");
    client.print(postStr.length());
    client.print("\n\n");
    client.print(postStr);

    //Logs na porta serial
    Serial.print("Temperatura do Ar: ");
    Serial.println(temperatura);
    Serial.print("Umidade do Ar: ");
    Serial.println(umidade);
  }
  client.stop();
}