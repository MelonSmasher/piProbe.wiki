Welcome to the piProbe wiki!

## Hardware Requirements

This project has a few hardware requirements, this is what I used.

* [SanDisk 16GB Ultra microSDXC Class 10](https://www.amazon.com/dp/B073K14CVB/ref=cm_sw_em_r_mt_dp_U_pflTCb54VR2DF)
* [HiLetgo DHT22/AM2302 Digital Temperature And Humidity Sensor Module](https://www.amazon.com/dp/B01N9BA0O4/ref=cm_sw_em_r_mt_dp_U_mflTCbRQ7YWK0)
* [Raspberry Pi 3 B+](https://www.amazon.com/dp/B07BDR5PDW/ref=cm_sw_em_r_mt_dp_U_tflTCbA0R9PAX)
* [Raspberry Pi 3 Model B/B+ Plus Power Supply 5V 3A](https://www.amazon.com/dp/B075XMTQJC/ref=cm_sw_em_r_mt_dp_U_uflTCbZNS8QSN)
* [Raspberry Pi 3 b+ Case, iUniker Raspberry Pi 3 Model B+](https://www.amazon.com/dp/B07D5FVLGN/ref=cm_sw_em_r_mt_dp_U_yflTCbY9HS4SZ)

The case is obviously no required, but probably a good idea for a real world deployment.

**Note: The DHT11 and DHT22 probes require that you solder a resistor onto the probe. The AM2302 is a DHT22 with the resistor already attached, so it does not require any soldering.**

## Installation

## Before you begin:
* Install the Pi into it's case
* Install the probe you've chosen, this is the GPIO Pinout configuration that I used: [GPIO Pinout](GPIO-Pinout)
* Install [balenaEtacher](https://www.balena.io/etcher/) on the computer you'll use to flash the SD card
* If you plan on using Balena, ensure that you have created an account at [Balena.io](https://balena.io)
* If you plan on using Balena, ensure you have the [balena-cli](https://www.balena.io/docs/reference/cli/#npm-install) installed

**Both methods assume you have an InfluxDB instance up and running somewhere on your network.** Setting up InfluxDB is outside the scope of this Wiki.

### Balena Installation (recommended)

This project is configured so that it can be easily deployed to a fleet of RaspberryPi 3/3+ nodes.
This is by far the lightest weight option. I've been able to cut the container down to 32mb!

Click here: [Balena Installation](Balena-Installation)

### Manual Installation

You can also manually install piProbe.
This option will require more upkeep, and is a much heavier option to setup.

Click here: [Manual Installation](Manual-Installation)
 