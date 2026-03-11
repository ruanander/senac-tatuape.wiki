## Arduino Ethernet

1. Equipamento

- Placa Arduino
- Placa de Rede
- Arduino IDE

---

2. codigo no arduino

```
/**
 Arduino Ethernet (Configurações básicas de rede)
 @author Ruan Anderson

*/

//bibliotecas usadas para este projeto
#include <SPI.h>
#include <Ethernet.h>

//pinos digitais que não podem ser usados: 0,1,4,10,11,12 e 13

// Gerar um endereço físico (MAC ADDRES) para esta placa
// htpp://ssl.crox.net/arduinomac
byte mac[6] = { 0x90, 0xA2, 0xDA, 0xA0, 0x17, 0x8A };

// Instalar (criar) um servidor
EthernetServer server(80);  //80 é a porta http

void setup() {
  Serial.begin(9600);
  // As linhas abaixo iniciam o servidor e atribui automaticamente um IP para o Arduino
  Ethernet.begin(mac);  //atriui o endereço MAC ao shield Ethernet
  server.begin();       //inicia o servidor

  // As linhas abaixo exibe o IP da placa Arduino
  serial.println("Arduino Ethernet Shield:");
  serial.print("IP: ");
  serial.println(Ethernet.localIP());  //identifica o IP
  serial.print("Máscara: ");
  serial.print(Ethernet.subnetMask());  //identifica a máscara de rede
  serial.print("Gateway: ");
  serial.print(Ethernet.gatewayIP());  //identifica o gateway
  serial.print("DNS: ");
  serial.print(Ethernet.dnsServerIP());  //identifica o DNS
}

void loop() {
}

```
---

3. Objetivo
Criar um IoT na placa de rede que está conectada no Arduino e poder configurar essa rede para usá-la.

Etapas:

1.
2.

---

4.
