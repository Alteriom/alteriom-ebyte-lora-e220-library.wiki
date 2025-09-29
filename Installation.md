# Installation Guide

Multiple installation methods are available for the Alteriom EByte LoRa E220 Library.

## Arduino IDE Installation

### Method 1: Arduino Library Manager (Recommended)

1. Open Arduino IDE
2. Go to **Tools** → **Manage Libraries**
3. Search for: `Alteriom_EByte_LoRa_E220`
4. Click **Install**

### Method 2: Manual Installation

1. Download the latest release from: https://github.com/Alteriom/EByte_LoRa_E220_Series_Library/releases
2. Extract the ZIP file
3. Copy the folder to your Arduino libraries directory:
   - **Windows**: `Documents\Arduino\libraries\`
   - **macOS**: `~/Documents/Arduino/libraries/`
   - **Linux**: `~/Arduino/libraries/`
4. Restart Arduino IDE

## PlatformIO Installation

Add to your `platformio.ini` file:

```ini
[env:your_board]
platform = your_platform
board = your_board
framework = arduino
lib_deps = 
    alteriom/Alteriom_EByte_LoRa_E220@^1.1.5
```

## NPM Installation (Advanced)

For Node.js projects or advanced integration:

```bash
# Public NPM package (no authentication required)
npm install alteriom-ebyte-lora-e220

# GitHub Packages (authentication required)
echo "@alteriom:registry=https://npm.pkg.github.com" >> .npmrc
npm install @alteriom/alteriom-ebyte-lora-e220
```

## Hardware Requirements

### Supported Boards
- Arduino Uno/Nano/Pro Mini
- ESP32 (all variants)
- ESP8266 (NodeMCU, Wemos D1, etc.)
- STM32 (Blue Pill, etc.)
- Raspberry Pi Pico
- SAMD21 (Arduino Zero, etc.)

### Supported E220 Modules
- E220-400T22D (22dBm, 433MHz)
- E220-400T30D (30dBm, 433MHz)
- E220-900T22D (22dBm, 915MHz)
- E220-900T30D (30dBm, 915MHz)
- All E220 series with LLCC68 chipset

### Wiring

Basic connections (adjust pins for your board):

| E220 Pin | Arduino | ESP32 | ESP8266 |
|----------|---------|-------|---------|
| VCC      | 3.3V    | 3.3V  | 3.3V    |
| GND      | GND     | GND   | GND     |
| RX       | Pin 2   | GPIO16| GPIO13  |
| TX       | Pin 3   | GPIO17| GPIO15  |
| AUX      | Pin 4   | GPIO15| GPIO12  |
| M0       | Pin 5   | GPIO21| GPIO14  |
| M1       | Pin 6   | GPIO19| GPIO4   |

**Important**: Use 3.3V power supply. For 5V boards, use voltage dividers on data lines.

## Verification

Test your installation with this simple sketch:

```cpp
#include "LoRa_E220.h"

LoRa_E220 e220ttl(&Serial2, 15, 21, 19); // Adjust pins for your board

void setup() {
  Serial.begin(9600);
  e220ttl.begin();
  
  Serial.println("Testing E220 Library...");
  
  ResponseStructContainer c = e220ttl.getConfiguration();
  if (c.status.code == 1) {
    Serial.println("✅ Library working correctly!");
    Configuration configuration = *(Configuration*) c.data;
    Serial.print("Device address: ");
    Serial.println(configuration.ADDH * 256 + configuration.ADDL);
  } else {
    Serial.println("❌ Library test failed: " + c.status.getResponseDescription());
  }
  
  c.close();
}

void loop() {
  // Your code here
}
```

## Troubleshooting

### Common Issues

1. **"Library not found"**
   - Restart Arduino IDE after installation
   - Check library is in correct directory
   - Verify library name spelling

2. **"No response from device"**
   - Check wiring connections
   - Verify power supply (3.3V)
   - Check if AUX pin is properly connected
   - Try different baud rates

3. **"Compilation errors"**
   - Update to latest Arduino IDE version
   - Check board package is up to date
   - Verify correct board selected

### Getting Help

- **GitHub Issues**: https://github.com/Alteriom/EByte_LoRa_E220_Series_Library/issues
- **Arduino Forum**: https://forum.arduino.cc/
- **Documentation**: See other wiki pages and repository README
