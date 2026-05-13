# RC522 RFID UID Reader

## Overview

This project reads RFID cards and tags using an MFRC522 RC522 RFID module connected to an Arduino-compatible board through SPI.

When a card or tag is placed near the reader, the program detects it, reads its UID, and prints the UID to the Serial Monitor. During startup, the program also checks the internal version register of the RC522 module to verify that communication with the reader is working correctly.

This project is a useful starting point for access control systems, attendance systems, identification projects, smart locks, inventory tracking, and RFID-based embedded applications.

## Features

- Reads RFID cards and tags using the MFRC522 RC522 module
- Communicates with the reader through SPI
- Prints card UID values to the Serial Monitor
- Checks the RC522 version register during startup
- Detects possible wiring or power issues
- Uses custom SPI pins
- Stops communication with the card after each read
- Simple and lightweight code structure

## Hardware Requirements

- Arduino-compatible development board
- MFRC522 RC522 RFID reader module
- RFID card or RFID tag compatible with the RC522 module
- Jumper wires
- USB cable for programming and serial communication

## Wiring

The RC522 module communicates through SPI.

Default pin configuration used in this project:

SCK  -> GPIO 18
MISO -> GPIO 19
MOSI -> GPIO 23
SS   -> GPIO 5
RST  -> GPIO 22

Typical wiring:

RC522 SDA / SS -> GPIO 5
RC522 SCK      -> GPIO 18
RC522 MOSI     -> GPIO 23
RC522 MISO     -> GPIO 19
RC522 RST      -> GPIO 22
RC522 GND      -> GND
RC522 3.3V     -> 3.3V

Important: Most RC522 modules must be powered with 3.3V. Do not connect the RC522 VCC pin to 5V unless your specific module clearly supports it.

The SPI bus is initialized in the code with:

SPI.begin(18, 19, 23, SS_PIN);

The RFID reader is created with:

MFRC522 rfid(SS_PIN, RST_PIN);

## Pin Configuration

The chip select and reset pins are defined as:

#define SS_PIN 5
#define RST_PIN 22

If you use different pins, update these definitions and the SPI.begin() parameters before uploading the code.

## Software Requirements

This project requires:

- Arduino IDE or PlatformIO
- Arduino framework
- SPI library
- MFRC522 library

If you are using Arduino IDE, install the required library from the Library Manager:

1. Open Arduino IDE.
2. Go to Tools > Manage Libraries.
3. Search for MFRC522.
4. Install the MFRC522 library.

## Installation

1. Clone this repository:

git clone https://github.com/your-username/rc522-rfid-uid-reader.git

2. Open the project in Arduino IDE or PlatformIO.

3. Install the MFRC522 library.

4. Connect the RC522 module to the board using the SPI wiring shown above.

5. Upload the code to your board.

6. Open the Serial Monitor at 115200 baud.

## Usage

After uploading the code, open the Serial Monitor.

During startup, the program initializes SPI and the RC522 reader. It then reads the RC522 version register.

Example successful startup:

Iniciando RC522...
Version RC522: 0x92
RC522 detectado. Acerca tarjeta...

Place an RFID card or tag close to the RC522 antenna. The UID will be printed in hexadecimal format:

UID: DE AD BE EF

Each card or tag has a unique identifier, although the UID length may vary depending on the tag type.

## Error Handling

If the RC522 module is not detected correctly, the Serial Monitor may show:

Iniciando RC522...
Version RC522: 0x0
ERROR: No hay comunicacion con el RC522. Revisa cables/alimentacion.

Or:

Iniciando RC522...
Version RC522: 0xFF
ERROR: No hay comunicacion con el RC522. Revisa cables/alimentacion.

A version value of 0x00 or 0xFF usually indicates a wiring, power, SPI, or module communication problem.

## How It Works

The program starts by opening serial communication at 115200 baud.

Then it initializes the SPI bus using custom pins:

SPI.begin(18, 19, 23, SS_PIN);

After that, the RC522 reader is initialized:

rfid.PCD_Init();

The program reads the RC522 version register:

byte version = rfid.PCD_ReadRegister(rfid.VersionReg);

This confirms whether the microcontroller can communicate with the RC522 module.

Inside the main loop, the program waits for a new RFID card:

rfid.PICC_IsNewCardPresent();

If a card is detected, it attempts to read the card serial number:

rfid.PICC_ReadCardSerial();

The UID bytes are then printed one by one in hexadecimal format.

After reading the card, the program stops communication with it:

rfid.PICC_HaltA();
rfid.PCD_StopCrypto1();

This prepares the reader for the next scan.

## Main Functions

setup()

Initializes serial communication, SPI, and the RC522 reader. It also checks the RC522 version register to confirm communication with the module.

loop()

Continuously waits for an RFID card or tag. When a valid card is detected, the UID is printed to the Serial Monitor.

## Project Structure

.
├── src
│   └── main.cpp
└── README.md

For Arduino IDE users, the code can also be used as a standard .ino sketch.

## Customization

You can extend this project for more advanced RFID applications.

Common improvements include:

- Comparing the UID against authorized cards
- Creating an access control system
- Activating a relay, LED, buzzer, or servo when a valid card is detected
- Storing authorized UIDs in EEPROM or flash memory
- Sending UID data to a web server
- Logging card scans with timestamps
- Displaying UID values on an OLED or LCD screen
- Combining RFID with WiFi or Bluetooth

## Troubleshooting

If the RC522 is not detected:

- Make sure the RC522 is powered with 3.3V.
- Check the GND connection.
- Verify the SPI wiring.
- Confirm that SDA/SS is connected to GPIO 5.
- Confirm that RST is connected to GPIO 22.
- Check that SCK, MISO, and MOSI match the pins used in SPI.begin().
- Try shorter jumper wires.
- Make sure the MFRC522 library is installed.
- Test the module with another example sketch.

If cards are not detected:

- Make sure the card or tag is compatible with the RC522 module.
- Place the card directly over the antenna area.
- Avoid metal surfaces near the reader.
- Check that the RC522 module is receiving stable 3.3V power.
- Try another card or tag.

If the UID output looks incomplete:

- Some RFID tags have different UID lengths.
- The program prints the number of UID bytes reported by the card.
- Add leading zeros in the print format if fixed-width output is required.

## Example Applications

- RFID access control
- Smart lock prototype
- Attendance registration system
- RFID-based login system
- Inventory identification
- Contactless user authentication
- Student ID reader
- Arduino RFID learning project

## License

This project is open-source and can be used, modified, and distributed freely for personal, educational, and professional purposes.
