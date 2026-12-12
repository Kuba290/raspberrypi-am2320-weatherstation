# raspberrypi-am2320-weatherstation

## Contents
- [Raspberry Pi 3B+ & AM2320 weather station (ENG version)](#raspberry-pi-3b--am2320-weather-station-eng-version)
  - [Connections (AM2320 - Raspberry Pi 3B+)](#connections-am2320---raspberry-pi-3b)
  - [Content of project](#content-of-project)
  - [Weather station](#weather-station)
  - [Weather forecast](#weather-forecast)
  - [Quick start](#quick-start)
- [Stacja pogodowa Raspberry Pi 3B+ z sensorem AM2320 (PL version)](#stacja-pogodowa-raspberry-pi-3b-z-sensorem-am2320-pl-version)
  - [Połączenia (AM2320 - Raspberry Pi 3B+)](#połączenia-am2320---raspberry-pi-3b)
  - [Zawartość projektu](#zawartość-projektu)
  - [Stacja pogodowa](#stacja-pogodowa)
  - [Prognoza pogody](#prognoza-pogody)
  - [Szybkie uruchomienie](#szybkie-uruchomienie)
- [Website layout / Wygląd strony](#website-layout--wygląd-strony)
  - [Weather station / Stacja pogodowa](#weather-station--stacja-pogodowa)
  - [Weather forecast / Prognoza pogody](#weather-forecast--prognoza-pogody)
 
---

## Raspberry Pi 3B+ & AM2320 weather station (ENG version)

### Connections (AM2320 - Raspberry Pi 3B+)
- **VDD** - Pin 1 (3.3V)
- **SDA** - Pin 3 (SDA)
- **GND** - Pin 9 (GND)
- **SCL** - Pin 5 (SCL)

### Content of project
- `static/icon.png` - favicon placeholder for the web interface
- `templates/index.html` - single-page interface for live sensor measurements and weather forecast
- `am2320_measure.py` - reads data from the AM2320 sensor and saves it to the database every 15 seconds
- `app.py` - Flask application reading sensor history from SQLite and passing weather/air quality data to the template
- `location.py` - coordinates and optional station ID for fetching weather forecast and air quality from [GIOŚ](https://powietrze.gios.gov.pl/pjp/content/api)

### Weather station
- **Measure time** - timestamp of the latest visible sensor reading
- **Current temperature** - in degrees Celsius (°C)
- **Heat Index** - calculated above 26°C (80°F) based on [NOAA formulas](https://en.wikipedia.org/wiki/Heat_index#Formula)
- **Current humidity** - relative humidity (%)
- **Temperature and humidity history charts** with selectable time range:
  - Last 1 hour
  - Last 3 hours
  - Last 12 hours
  - Last 24 hours

### Weather forecast
Based on the [Open-Meteo API](https://open-meteo.com), the following data is fetched:
- **Current conditions**:
  - Temperature
  - Humidity
  - Precipitation
  - Current weather (mapped from weather codes to Polish condition names based on [WMO CODE TABLE 4677](https://www.nodc.noaa.gov/archive/arc0021/0002199/1.1/data/0-data/HTML/WMO-CODE/WMO4677.HTM))
  - Air quality (when `station_id` is configured)
- **Daily forecast (10 days)**:
  - Date
  - Weather
  - Max / min temperature
  - Precipitation sum
  - Sunrise & sunset
  - Moonrise & moonset (with current moon phase)
- **Hourly forecast (next 240 hours)** with a combined temperature and precipitation chart:
  - Date and time
  - Weather
  - Temperature
  - Humidity
  - Precipitation probability
  - Precipitation
 
### Quick start

1. Enable I2C on Raspberry Pi (`sudo raspi-config` -> *Interface Options* -> *I2C*) and install Python dependencies (`flask`, `requests`, `smbus2`, `sqlite3`).
2. Configure coordinates (and optional GIOS `station_id`) in `location.py`.
3. Start the sensor logging script:
   ```bash
   nohup python am2320_measure.py &
   ```
4. Start the Flask web server:
   ```bash
   nohup python app.py &
   ```
5. Open `http://<raspberry-pi-ip>:5000` in your browser.

---

## Stacja pogodowa Raspberry Pi 3B+ z sensorem AM2320 (PL version)

### Połączenia (AM2320 - Raspberry Pi 3B+)
- **VDD** - Pin 1 (3,3V)
- **SDA** - Pin 3 (SDA)
- **GND** - Pin 9 (GND)
- **SCL** - Pin 5 (SCL)

### Zawartość projektu
- `static/icon.png` - ikona favicon dla interfejsu webowego
- `templates/index.html` - widok stacji pogodowej oraz prognozy pogody w jednym szablonie
- `am2320_measure.py` - odczyt danych z czujnika AM2320 i zapis do bazy danych co 15 sekund
- `app.py` - aplikacja Flask pobierająca dane z bazy SQLite oraz przekazująca prognozę i jakość powietrza do szablonu
- `location.py` - współrzędne geograficzne oraz opcjonalny identyfikator stacji do pobierania prognozy pogody i jakości powietrza z [GIOŚ](https://powietrze.gios.gov.pl/pjp/content/api)

### Stacja pogodowa
- **Czas pomiaru** - godzina ostatniego odczytu z czujnika widocznego na stronie
- **Aktualna temperatura** - w stopniach Celsjusza (°C)
- **Heat Index** - obliczany powyżej 26°C na podstawie [równań NOAA](https://en.wikipedia.org/wiki/Heat_index#Formula)
- **Aktualna wilgotność** - wilgotność względna (%)
- **Wykresy historii temperatury i wilgotności** z wyborem zakresu:
  - Ostatnia godzina
  - Ostatnie 3 godziny
  - Ostatnie 12 godzin
  - Ostatnie 24 godziny

### Prognoza pogody
Na podstawie API [Open-Meteo](https://open-meteo.com) pobierane są następujące dane:
- **Warunki bieżące**:
  - Temperatura
  - Wilgotność
  - Opady
  - Bieżąca pogoda (tłumaczenie kodów pogody na polskie nazwy, np. „Pochmurno”, na podstawie [WMO CODE TABLE 4677](https://www.nodc.noaa.gov/archive/arc0021/0002199/1.1/data/0-data/HTML/WMO-CODE/WMO4677.HTM))
  - Jakość powietrza (jeśli podano `station_id`)
- **Prognoza dzienna (10-dniowa)**:
  - Data
  - Pogoda
  - Temperatura maksymalna i minimalna
  - Suma opadów
  - Wschód i zachód Słońca
  - Wschód i zachód Księżyca (wraz z fazą Księżyca)
- **Prognoza godzinowa (na 240 godzin)** wraz z wykresem temperatury i opadów:
  - Data i godzina
  - Pogoda
  - Temperatura
  - Wilgotność
  - Szansa opadów
  - Opady
 
### Szybkie uruchomienie

1. Włącz I2C na Raspberry Pi (`sudo raspi-config` -> *Interface Options* -> *I2C*) oraz zainstaluj wymagane pakiety Pythona (`flask`, `requests`, `smbus2`, `sqlite3`).
2. Uzupełnij współrzędne (oraz opcjonalnie `station_id` z GIOS) w pliku `location.py`.
3. Uruchom skrypt zapisujący odczyty z czujnika do bazy:
   ```bash
   nohup python am2320_measure.py &
   ```
4. Uruchom aplikację webową Flask:
   ```bash
   nohup python app.py &
   ```
5. Otwórz w przeglądarce adres `http://<adres-ip-raspberry-pi>:5000`.

---

## Website layout / Wygląd strony

### Weather station / Stacja pogodowa
![Stacja pogodowa](https://github.com/user-attachments/assets/fab34ce7-3ef5-4ab9-8cbe-0eb2a1593598)

### Weather forecast / Prognoza pogody
![Prognoza pogody](https://github.com/user-attachments/assets/0f8241b0-43c9-49e5-8bde-2dbbe028870d)
