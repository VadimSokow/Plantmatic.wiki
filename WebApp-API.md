# Ziel

Die API stellt alle erforderlichen Funktionen und Daten für die WebApp bereit.
**Daten:**
- alle Geräte des Nutzers
- aktuelle Sensor- und Zustandsdaten des Geräts
- historische Daten des Geräts
- aktuelle Konfiguration des Geräts
**Funktionen:**
 - sofortige Zustandsabfrage
 - Änderung der Konfiguration
 - Ausführen von Funktionen, wie Pumpe an / aus

# Tech-Stack

Da die WebApp, sowie die serverless Functions bereits mit Typescript und Nodejs entwickelt werden, wird auch die WebApp auf die gleiche Technologie setzten. Es wird ein WebServer mit `Express` auf basis von NodeJS und Typescript entwickelt.
Als Authentifizierungsprovider kommt Azure AD B2C zum Einsatz. Dieser verwaltet die Nutzerkonten.

# Datenbank

Die Datenbank ist eine CosmosDB, mit mehreren Containern, also Sammlungen von Daten. In diesen befinden sich sowohl die historischen Zustände der Geräte, als auch die Zuordnung zwischen Nutzer und Gerät, als auch die aktuelle Konfiguration.

# TODO:
- Geräteverwaltung
	- Hinzufügen
	- Entfernen
	- Rechtevergabe an andere Konten
		- ==optional, prüfen ob machbar in der Zeit==

---
# Endpunkte

## Geräte

### Alle Geräte

| Feld             | Beschreibung                                            |
| ---------------- | ------------------------------------------------------- |
| **Name**         | `allDevices`                                            |
| **Methode**      | GET                                                     |
| **Pfad**         | `/api/v1/devices`                                       |
| **Auth**         | User, Bearer Token (JWT)                                |
| **Beschreibung** | Listet alle Geräte auf, auf die der Nutzer Zugriff hat. |

**Antwort** (200 OK)
```json
{
	"devices": [{
		"id": string,
		"owner": string,
		"type": string
	}, ...]
}
```

**Fehler:**
- 401 Unauthorized

### Geräte Details

| Feld             | Beschreibung                                            |
| ---------------- | ------------------------------------------------------- |
| **Name**         | `deviceDetails`                                         |
| **Methode**      | GET                                                     |
| **Pfad**         | `/api/v1/device/{id}`                                   |
| Parameter        | `id: string` - die Geräte ID, wie im IoT Hub            |
| **Auth**         | User, Bearer Token (JWT)                                |
| **Beschreibung** | Listet die Details eines Geräts auf.                    |

**Antwort** (200 OK)
```json
{
	"id": string,
	"owner": string,
	"type": string,
	"position": {
		"lon": float | null,
		"lat": float | null,
		"text": string | null,
	},
	"config": {
		"send_Frequency": int,
		"min_soil_moisture_percent": int,
		"max_soil_moisture_percent": int
		// weiteres nach Dominic
	},
	"state": {
		"timestamp": long,
		"temperature_celsius": int,
		"humidity_percent": int,
		"soil_moisture_percent": int,
		"light_level_percent": int,
		"pump_on": bool,
		"led_color": string
	}
}
```

**Fehler:**
- 401 Unauthorized
- 404 Not Found

### Konfiguration

| Feld             | Beschreibung                                            |
| ---------------- | ------------------------------------------------------- |
| **Name**         | `deviceConfig`                                          |
| **Methode**      | POST                                                    |
| **Pfad**         | `/api/v1/device/{id}/config`                            |
| Parameter        | `id: string` - die Geräte ID, wie im IoT Hub            |
| **Auth**         | User, Bearer Token (JWT)                                |
| **Beschreibung** | Gibt die aktuelle Konfiguration des Geräts zurück       |

**Request Body**
```json
{
	"send_Frequency": int | null,
	"min_soil_moisture_percent": int | null,
	"max_soil_moisture_percent": int | null
}
```

**Antwort** (200 OK)

**Fehler:**
- 401 Unauthorized
- 404 Not Found
- 500 Internal Server Error
	- Erstmal für denn Fall, falls die Konfiguration nicht geschrieben werden konnte.

## Zustände
### aktueller Gerätezustand

| Feld             | Beschreibung                                        |
| ---------------- | --------------------------------------------------- |
| **Name**         | `deviceState`                                       |
| **Methode**      | GET                                                 |
| **Pfad**         | `/api/v1/device/{id}/state`                         |
| Parameter        | `id: string` - die Geräte ID, wie im IoT Hub        |
| **Auth**         | User, Bearer Token (JWT)                            |
| **Beschreibung** | Gibt den letzten bekannten Zustand des Gerätes aus. |

**Antwort** (200 OK)
```json
{
	"id": string,
	"state": {
		"timestamp": long,
		"temperature_celsius": int,
		"humidity_percent": int,
		"soil_moisture_percent": int,
		"light_level_percent": int,
		"pump_on": bool,
		"led_color": string
	}
}
```

**Fehler:**
- 401 Unauthorized
- 404 Not Found

### historische Gerätezustände

| Feld             | Beschreibung                                                                                                                                                          |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Name**         | `historicDeviceStates`                                                                                                                                                |
| **Methode**      | GET                                                                                                                                                                   |
| **Pfad**         | `/api/v1/device/{id}/state/historic/{from}/{to}`                                                                                                                      |
| Parameter        | `id: string` - die Geräte ID, wie im IoT Hub<br>`from: long` - Startzeitpunkt in Unix Timestamp<br>`to: long` - Endzeitpunkt in Unix Timestamp<br>(beide in Sekunden) |
| **Auth**         | User, Bearer Token (JWT)                                                                                                                                              |
| **Beschreibung** | Listet alle Zuständes des Geräts innerhalb des angeforderten Zeitraums auf.                                                                                                                   |

**Antwort** (200 OK)
```json
{
	"id": string,
	"states": [{
		"timestamp": long,
		"temperature_celsius": int,
		"humidity_percent": int,
		"soil_moisture_percent": int,
		"light_level_percent": int,
		"pump_on": bool,
		"led_color": string
	}, ...]
}
```

**Fehler:**
- 401 Unauthorized
- 404 Not Found

## Funktionen (Befehle)

### Zustand anfordern

| Feld             | Beschreibung                                                                                                                        |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Name**         | `deviceStateRequest`                                                                                                              |
| **Methode**      | GET                                                                                                                                 |
| **Pfad**         | `/api/v1/device/{id}/state/request?timeout`                                                                                         |
| Parameter        | `id: string` - die Geräte ID, wie im IoT Hub<br>`timeout: int` - max Zeit (Sekunden) welche auf eine Antwort gewartet wird. (1 - 3) |
| **Auth**         | User, Bearer Token (JWT)                                                                                                            |
| **Beschreibung** | Fordert vom Gerät den neusten Zustand an. Meldet diesen zurück, sollte er innerhalb des `timeout`s aufgelöst werden konnte, sonst eine Bestätigung für die Anforderung.                                                                                          |

**Antwort** (200 OK)
Wenn innerhalb des `timeouts` das Ergebnis vorliegt:
```json
{
	"id": string,
	"states": [{
		"timestamp": long,
		"temperature_celsius": int,
		"humidity_percent": int,
		"soil_moisture_percent": int,
		"light_level_percent": int,
		"pump_on": bool,
		"led_color": string
	}, ...]
}
```
**Antwort** (201 Created)
Wenn die Anfrage erstellt wurde, aber das Ergebnis noch nicht vorliegt.

**Fehler:**
- 401 Unauthorized
- 404 Not Found

### Pumpe steuern

| Feld             | Beschreibung                                 |
| ---------------- | -------------------------------------------- |
| **Name**         | `devicePumpAction`                           |
| **Methode**      | POST                                         |
| **Pfad**         | `/api/v1/device/{id}/command/pump`           |
| Parameter        | `id: string` - die Geräte ID, wie im IoT Hub |
| **Auth**         | User, Bearer Token (JWT)                     |
| **Beschreibung** | Ändert den Zustand der Pumpe auf dem Gerät.  |

**Request Body**
Starten der Pumpe, `duration` in Sekunden und `> 0`:
```json
{
	"action": "on",
	"duration": int,
}
```
Stoppen der Pumpe:
```json
{
	"action": "off"
}
```

**Antwort** (200 OK)
Wenn innerhalb des `timeouts` das Ergebnis vorliegt:
```json
{
	"id": string,
	"states": [{
		"timestamp": long,
		"temperature_celsius": int,
		"humidity_percent": int,
		"soil_moisture_percent": int,
		"light_level_percent": int,
		"pump_on": bool,
		"led_color": string
	}, ...]
}
```
**Antwort** (201 Created)
Wenn die Anfrage erstellt wurde, aber das Ergebnis noch nicht vorliegt.

**Fehler:**
- 401 Unauthorized
- 404 Not Found