This page outlines the design of a development kit for the boat, used for local development away from the actual boat. The shoreside does not have a development kit as it is more portable and can be used for local development

## Parts list

Functional Component|Part
|----|----|
12 V Power|120 VAC/12 VDC Power Adapter, 2 A minimum
5 V Power|120 VAC/12 VDC Power Adapter, 2 A minimum
Onboard Computer|[Raspberry Pi Model 3B](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/)
Propulsion Controller|[Arduino Nano*](https://www.arduino.cc/en/Main/arduinoBoardNano)
Motor Driver|[Pololu 2s12v10](https://www.pololu.com/product/1112)
Wireless Controller|[Arduino Nano*](https://www.arduino.cc/en/Main/arduinoBoardNano)
Wireless Transceiver|[RFM69HCW Breakout](https://www.adafruit.com/products/3070)
Networking|Wireless Router
GPS Module|[MTK3339](https://www.adafruit.com/products/746)
Electron Transport|Wire

*The Arduino Nano is a smaller, less expensive functional equivalent of the Arduino Uno, having the same onboard microcontroller (ATmega328) and the same pinout. It is better suited to a development kit.