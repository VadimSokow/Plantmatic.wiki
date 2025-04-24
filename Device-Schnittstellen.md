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
    "plant_name": "Kaktus",
    "max_humidity_percent": 55,
    "min_humidity_percent": 15,
    "max_soil_moisture_percent": 45,
    "min_soil_moisture_percent": 10,
    "max_temperature_celsius": 35,
    "min_temperature_celsius": 18,
    "max_light_level_percent": 99,
    "min_light_level_percent": 33,
  }
},
```
<mark>Max. und Min. Werte für Temperatur, Licht und Luftfeuchtigkeit können wir nicht beeinflussen. Braucht der Pi die überhaupt?</mark>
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

| Variablenname | Datentyp | Einheit | Sensor | Genauigkeit | Messbereich |
| -------- | ------- | ------- | ------- | ------- | ------- |
| temperature_celsius | integer / null | °C | DHT11 | +-2°C | 0 - 50°C |
| humidity_percent | integer / null | % | DHT11 | +-5% | 20 - 90% |
| soil_moisture_percent | integer / null | % | capacitive soil moisture sensor v1.2 | / | 0 - 100% (muss selbst kalibriert werden) |
| light_level_percent | integer / null | % | KY-018, LDR | / | 0 - 100% (muss selbst kalibriert werden) |
| pump_on | bool |
| led_color | ? |
| send_Frequency | integer | Sekunden |
| command, action, | string | 


