# Mikrokosmos
<img src="https://github.com/Yooru6/Urbanfarmlab/blob/main/Pictures/Mikrokosmos.jpg" width="50%" height="50%">

The Mikrokosmos is a greenhouse equipped with measuring equipment and it is located on the Metropolia's Myyrmäki campus. It is equipped with an ebb and flow hydroponic system and the growing medium used is leca-gravel. The climate of Mikrokosmos is optimized to be optimal for plant growth. Mikrokosmos's climate related data is collected by sensors and stored in a firebase database and on a google sheet by utilizing Particle Cloud and Google Cloud Platform. Sensor data is stored in a database every 30 minutes.

The Mikrokosmos has also been provided with an open-API with which anyone can access the data. Api calls and source code can also be found in [from here](https://github.com/Yooru6/Urbanfarmlab/tree/main/MikrokosmosAPI).

<img src="https://github.com/Yooru6/Urbanfarmlab/blob/main/Pictures/Mikrokosmos-diagram1.PNG" width="100%" height="100%">

[From here](https://github.com/Yooru6/Urbanfarmlab/wiki/Installation-Guide) you will find the work steps and source codes related to building a Mikrokosmos measurment device.

## Parts for measuring equipment
<img src="https://github.com/Yooru6/Urbanfarmlab/blob/main/Pictures/Measuring%20device.jpeg" width="40%" height="40%">

From below you will find a list of required parts. You also need cables and breadbroad which aren't included in the lists.

### Basic parts
| Parameter | Sensor | Info |
| ----------- | ----------- | ----------- |
| Microcontroller | Particle Photon |[Datasheet](https://docs.particle.io/datasheets/wi-fi/photon-datasheet/ "Particle Photon datasheet")|
| Case | device case 225x200x110 |[Biltema](https://www.biltema.fi/rakentaminen/sahkoasennustarvikkeet/asennusputket/laitekotelo-2000021290 "Device case")|
| Wifi antenna | WIFI-ANTENNA 2,4GHz U.FL-Ipex 100mm |[Partco](https://www.partco.fi/en/antennas/wifigsm3g4g-antennas/18982-by2400fpcb.html "Wifi antenna 2.4ghz")|

### Sensors
| Parameter | Sensor | Info |
| ----------- | ----------- | ----------- |
| Temperature & Humidity | DHT22 |[Adafruit](https://www.adafruit.com/product/385 "Adafruit-DHT22")|
| Temperature | DS18B20 |[Adafruit](https://www.adafruit.com/product/381 "Adafruit-DS18B20")|
| pH | DFRobot SEN0161 v1.0 interface with Hanna HI-1286 electrode |[Hanna Instruments](https://www.hannanorden.se/shop/sv/elektroder-ph-och-orp/8726-ph-electrode-plastic-body.html?search_query=HI-1286&results=6 "Hanna Instruments - HI-1286"), [DFRobot](https://wiki.dfrobot.com/Analog_pH_Meter_Pro_SKU_SEN0169 "DFRobot v1.0 interface")|
| Electric conductivity | DFR0300 |[Adafruit](https://www.dfrobot.com/product-1123.html "DFRobot 0300 - electrical conductivity sensor")|
| Co2 | CCS811 |[Adafruit](https://www.sparkfun.com/products/14193 "Sparkfun - CCS811 Co2-sensor")|
| Light | TEMT6000 |[Adafruit](https://www.sparkfun.com/products/8688 "Sparkfun - TEMT6000 light-sensor")|
