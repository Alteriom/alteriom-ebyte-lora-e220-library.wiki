# API Reference

> ## 🔬 **[NEW: Enhanced Doxygen API Documentation →](https://alteriom.github.io/EByte_LoRa_E220_Series_Library/doxygen-api)**
> **Comprehensive API documentation extracted from source code with detailed parameter descriptions, return values, and usage examples.**

---

This page contains the complete API reference for the Alteriom EByte LoRa E220 Library.

## Core Classes

### LoRa_E220

The main class for interacting with EByte LoRa E220 devices.

#### Constructor
```cpp
LoRa_E220(HardwareSerial* serial, byte auxPin, byte m0Pin, byte m1Pin)
LoRa_E220(SoftwareSerial* serial, byte auxPin, byte m0Pin, byte m1Pin)
```

#### Core Methods

- `begin()` - Initialize the device
- `getConfiguration()` - Read current device configuration
- `setConfiguration(Configuration configuration)` - Write device configuration
- `sendMessage(String message)` - Send transparent transmission
- `sendFixedMessage(byte ADDH, byte ADDL, byte CHAN, String message)` - Send fixed transmission
- `sendBroadcastFixedMessage(byte CHAN, String message)` - Send broadcast message
- `receiveMessage()` - Receive incoming messages
- `getModuleInformation()` - Get device information and capabilities

#### Configuration Methods

- `setMode(MODE_TYPE mode)` - Set device operating mode
- `getMode()` - Get current operating mode
- `setAddress(word address)` - Set device address
- `setChannel(byte channel)` - Set communication channel
- `setSpeedParityBit(UART_PARITY parity)` - Set UART parity
- `setSpeedUARTDatte(UART_BPS_TYPE baudRate)` - Set UART baud rate
- `setSpeedAirDataRate(AIR_DATA_RATE airDataRate)` - Set air data rate

## Data Structures

### Configuration
Main configuration structure for device settings.

### ModuleInformation  
Device information including model, version, and capabilities.

### ResponseStatus
Result status for operations with descriptive messages.

For complete code examples, see the [Examples](Examples) page.
