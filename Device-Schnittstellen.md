# JSON-Objekte
## Alle Werte plus Status Beispiel

## Device Twin
Zur Configuration des Raspi.
### Reported
Aktuelle Konfiguration der Pflanzen des Geräts.
```json
{
  "$version": 81, 
  "5d72abe1-e1e9-4b63-a630-21860e7af5a0": {
    "maxSoilMoisture": 70, 
    "measuring_interval": 60, 
    "minSoilMoisture": 40, 
    "slot_num": 1
  },
    "6d72abe1-e1e9-4b63-a630-95827t7af5b6": null
}
```
### Desired
Konfiguration die erwartet wird. Zum Beispiel Nutzer ändert den Intervall in dem Messdaten der Pflanze ermittelt werden soll. 
```json
{
  "$version": 81, 
  "5d72abe1-e1e9-4b63-a630-21860e7af5a0": {
    "maxSoilMoisture": 70, 
    "maxTemperature": 28, 
    "measuring_interval": 60, 
    "minSoilMoisture": 40, 
    "minTemperature": 18, 
    "slot_num": 1
  },
    "6d72abe1-e1e9-4b63-a630-95827t7af5b6": null
}
```
<mark>max_light_level_percent","min_light_level_percent" Vielleicht mit LED Ring beeinflussbar.</mark>
## Allgemeine Messages
Nachricht die die aktuellen Telemetriedaten einer Pflanze enthält. Fehlende Messwerte, beispielsweise durch fehlerhafte Sensoren, werden durch den Wert -999 ersetzt.

### Normale Nachricht
```Json
{
  "5d72abe1-e1e9-4b63-a630-21860e7af5a0": {
    "temperature_celsius": 70,
    "humidity_percent": 10,
    "soil_moisture_percent": 60,
    "light_level_lux": 10
  }
}
```

### Nachricht mit fehlerhaften Sensor
```Json
{
  "5d72abe1-e1e9-4b63-a630-21860e7af5a0": {
    "humidity_percent": 70,
    "temperature_celsius": -999,
    "soil_moisture_percent": 60,
    "light_level_lux": 10
  }
}
```

# Datentypen und Einheiten

**null** nur bei schweren Sensorfehlern oder Defekten. Normale einmalige Lesefehler werden im Device abgefangen und es wird erneut gemessen.

| Variablenname | Datentyp | Einheit | Sensor | Genauigkeit | Messbereich | Protokoll
| -------- | ------- | ------- | ------- | ------- | ------- | ------- |
| temperature_celsius | integer / null | °C | DHT11 | +-2°C | 0 - 50°C | 1 wire bus |
| humidity_percent | integer / null | % | DHT11 | +-5% | 20 - 90% | 1 wire bus |
| soil_moisture_percent | integer / null | % | capacitive soil moisture sensor v1.2 | / | 0 - 100% (muss selbst kalibriert werden) | Analog/I²C über ADC |
| light_level_percent | integer / null | Lux | KY-018, LDR | / | 0 - ? (muss selbst kalibriert werden) | Analog/I²C über ADC |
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
Sensor ist nicht perfekt linear (Siehe Dokumentation für die Kurve).
Funktion in Device ist eine Annäherung durch eine lineare Funktion.
Sensor Dunkel -> 0Lux -> 3.3V von 3.3V
Sensor Hell -> 800Lux -> 0.2V von 3.3V
Sensor hell nicht wirklich ausreichend für Pflanzen. (Bis zu 3000Lux benötigt für mache Pflanzen)
Spannung aber schon an der Grenze -> für höhere Lux werte und genauere Messungen besseren Sensor kaufen.
Funktion extrapoliert aber auch über 800Lux

Für Dokumentation:
Pins für die Erweiterung von mehr als einer Pumpe, LED Ampel und Bodenfeuchtesensoren angeben.

