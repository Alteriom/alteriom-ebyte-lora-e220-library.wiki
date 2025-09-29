# Examples

This page contains examples for using the Alteriom EByte LoRa E220 Library.

## Basic Usage Examples

### 1. Device Configuration

Read and display current device configuration:

```cpp
#include "LoRa_E220.h"

LoRa_E220 e220ttl(&Serial2, 15, 21, 19); // ESP32 configuration

void setup() {
  Serial.begin(9600);
  e220ttl.begin();
  
  ResponseStructContainer c = e220ttl.getConfiguration();
  Configuration configuration = *(Configuration*) c.data;
  
  Serial.println("Current Configuration:");
  Serial.print("Address: "); Serial.println(configuration.ADDH * 256 + configuration.ADDL);
  Serial.print("Channel: "); Serial.println(configuration.CHAN);
  Serial.print("Speed: "); Serial.println(configuration.SPED.getUARTBaudRate());
  
  c.close();
}
```

### 2. Send Message

Send a simple message using transparent transmission:

```cpp
void loop() {
  ResponseStatus rs = e220ttl.sendMessage("Hello from Arduino!");
  
  if (rs.code == 1) {
    Serial.println("Message sent successfully");
  } else {
    Serial.println("Error sending message: " + rs.getResponseDescription());
  }
  
  delay(5000);
}
```

### 3. Receive Messages

Listen for incoming messages:

```cpp
void loop() {
  if (e220ttl.available()) {
    ResponseContainer rc = e220ttl.receiveMessage();
    
    if (rc.status.code == 1) {
      Serial.println("Received: " + rc.data);
    }
    
    rc.close();
  }
  
  delay(100);
}
```

### 4. Fixed Transmission

Send message to specific address and channel:

```cpp
// Send to address 0x0002, channel 23
ResponseStatus rs = e220ttl.sendFixedMessage(0x00, 0x02, 23, "Fixed message");
```

### 5. Broadcast Message

Send broadcast message on specific channel:

```cpp
ResponseStatus rs = e220ttl.sendBroadcastFixedMessage(23, "Broadcast to all devices");
```

## Advanced Examples

### Configuration with Custom Settings

```cpp
Configuration configuration;
configuration.ADDH = 0x00;
configuration.ADDL = 0x01;
configuration.CHAN = 23;
configuration.SPED.uartBaudRate = UART_BPS_9600;
configuration.SPED.airDataRate = AIR_DATA_RATE_2_4K;
configuration.SPED.uartParity = MODE_00_8N1;

ResponseStatus rs = e220ttl.setConfiguration(configuration, WRITE_CFG_PWR_DWN_SAVE);
```

### Wake on Radio (WOR)

```cpp
// Set WOR transmitter mode
ResponseStatus rs = e220ttl.setMode(MODE_1_WOR_TRANSMITTER);

// Send WOR message
rs = e220ttl.sendMessage("WOR Message");

// Return to normal mode
rs = e220ttl.setMode(MODE_0_NORMAL);
```

## Platform-Specific Examples

See the `examples/` directory in the repository for complete, ready-to-use examples for:
- Arduino Uno/Nano
- ESP32
- ESP8266  
- STM32
- Raspberry Pi Pico

Each example includes detailed comments and wiring diagrams.
