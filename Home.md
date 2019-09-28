Welcome to the home-guard wiki!

# Installation

## ESP32 Library Installation

- Install [Arduino IDE on Ubuntu](https://www.arduino.cc/en/Guide/Linux). Install on `/opt` instead of `~/Downloads`.
- Install [ESP32 library](https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/boards_manager.md) on Arduino IDE.
- Add user to `dialout` group with `sudo usermod -a -G dialout $USER`, then log in again. [See answer](https://askubuntu.com/questions/58119/changing-permissions-on-serial-port).
- If upload fails, decrease upload speed

## DHT11

- On Arduino IDE's Library Manager, install [DHT sensor library for ESPx](https://desire.giesecke.tk/index.php/2018/01/30/esp32-dht11/)

# Specs

## DHT11

- [Datasheet](http://www.circuitbasics.com/wp-content/uploads/2015/11/DHT11-Datasheet.pdf)
- 3-5V power and IO
- 2.5mA max current
- Humidity range of 20-90% and 5% accuracy
- Temperature range of 0-50°C and ±2°C accuracy
- Sampling rate > 1 Hz

## Light-Sensitive Resistor

- Range > 1MOhm (pitch black), 1.5kOhm (HIRoLab light)

# Definitions

- **Relative Humidity**: Ratio of density of water vapor on the air to the density of water vapor on the air in the condition where water vapor starts to condensate, eg. at 100% the wall starts to form dew. In lower temperatures, water vapor condensates easier.

