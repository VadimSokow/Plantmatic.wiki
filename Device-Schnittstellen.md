# JSON-Objekte
## Alle Werte plus Status Beispiel
### Reported
```json
{
  "temperature_celsius": 23,
  "humidity_percent": 55,
  "soil_moisture_percent": 45,
  "light_level_percent": 75,
  "pump_on": true,
  "led_color": ""
}
```
### Desired
```json
"Config": {
  {
    "send_Frequency": "5",
    "max_humidity_percent": 55,
    "min_humidity_percent": 15,
  }
},
```
<mark>max_light_level_percent","min_light_level_percent" Vielleicht mit LED Ring beeinflussbar.</mark>
### Allgemeine Messages
```Json
{
  "command": "PUMP_CONTROL",
  "action": "START",
  "duration_seconds": 5.0
}
{
  "command": "PUMP_CONTROL",
  "action": "STOP"
}
```

# Datentypen und Einheiten

**null** nur bei schweren Sensorfehlern oder Defekten. Normale einmalige Lesefehler werden im Device abgefangen und es wird erneut gemessen.

| Variablenname | Datentyp | Einheit | Sensor | Genauigkeit | Messbereich | Protokoll
| -------- | ------- | ------- | ------- | ------- | ------- | ------- |
| temperature_celsius | integer / null | °C | DHT11 | +-2°C | 0 - 50°C | 1 wire bus |
| humidity_percent | integer / null | % | DHT11 | +-5% | 20 - 90% | 1 wire bus |
| soil_moisture_percent | integer / null | % | capacitive soil moisture sensor v1.2 | / | 0 - 100% (muss selbst kalibriert werden) | Analog/I²C über ADC |
| light_level_percent | integer / null | % | KY-018, LDR | / | 0 - 100% (muss selbst kalibriert werden) | Analog/I²C über ADC |
| pump_on | bool |
| led_color | ? |
| send_Frequency | integer | Sekunden |
| command, action, | string | 


# Sensoren Pins
![](https://t1.daumcdn.net/cfile/tistory/221C39505651994E13)

https://www.mouser.com/datasheet/2/758/DHT11-Technical-Data-Sheet-Translated-Version-1143054.pdf?srsltid=AfmBOop9T8603chbdRWQN3Byfaq4FcXGXjKT3GmIfrFBtg0BZmhWKapn
https://wiki.hshl.de/wiki/index.php/Temperatur-_und_Feuchtigkeitssensor_DHT11

![](https://www.az-delivery.de/cdn/shop/products/ads1115-adc-modul-16bit-4-kanale-fur-raspberry-pi-700071.jpg?v=1679398263&width=1200)

https://www.ti.com/lit/ds/symlink/ads1115.pdf?ts=1745869294718&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252Fde-de%252FADS1115

![](https://lastminuteengineers.com/wp-content/uploads/arduino/Capacitive-Soil-Moisture-Sensor-Pinout.png)

https://cdn.shopify.com/s/files/1/1509/1638/files/Hygrometer_V1.2_Sensor_Modul_Datenblatt_AZ-Delivery_Vertriebs_GmbH.pdf?v=1608545956
https://cdn.shopify.com/s/files/1/1509/1638/files/Hygrometer_V1.2_Pinout.pdf?v=1608546232
https://cdn.shopify.com/s/files/1/1509/1638/files/Hygrometer_V1.2_Connection_Diagrams.pdf?v=1608546235

![](https://www.berrybase.de/thumbnail/9e/25/2c/1729501851/KY-018LDRFotowiderstandsModulmitanalogemAusgang-111688_1920x1920.jpg?ts=1729501852)
https://www.berrybase.de/ky-018-ldr-fotowiderstands-modul-mit-analogem-ausgang

![PlantmaticVerkabelung](https://github.com/user-attachments/assets/5b15d305-ba25-46fd-9417-2798d9afa6f8)
