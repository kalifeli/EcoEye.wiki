# Requisiti

Questo documento elenca i requisiti funzionali e non funzionali necessari per il corretto funzionamento di EcoEye.

## 1. Requisiti Funzionali

1. **Registrazione Audio**:
   - L’app Android deve acquisire audio dal microfono in tempo reale.
   - Formato di registrazione: PCM 16 bit incapsulato in un container `.m4a`.

2. **Trasmissione Audio**: 
   - L'app Android deve inviare i file audio sul bucket di input di AWS S3.
  
3. **Amazon Transcribe**:
   - Un trigger S3 avvia la Lambda che esegue la trascrizione con Amazon Transcribe.
   - la lambda pubblica il risultato in formato json sul bucket di output. Il contenuto nella trascrizione si trova nel campo `{ "transcription": "..." }`.

4. **Pubblicazione della trascrizione**:
   - Una Lambda si occupa solamente della pubblicazione della trascrizione su un topic MQTT.

5. **Ricezione e visualizzazione trascrizione**:
   - Il modulo ESP32 si sottoscrive al topic MQTT e riceve i JSON di trascrizione.
   - Il codice dell'ESP32 si occupa di gestire la ricezione, estrendo il campo `trascription:` e visualizzandolo sul display OLED 0,96'.

6. **Interfaccia Utente Intuitiva**:
   - UI intuitiva che presenta : 
       - un pulsante per avviare o stoppare la registrazione
       - una sezione per inviare messaggi rapidi al display senza necessità di interagire con il microfono

7. **Sezione "Messaggi Rapidi"**:
   - creazione di una sezione per inviare messaggi pre-costituiti all'esp32.
   - i messaggi vengono inviati sul topic MQTT.

## 2. Requisiti non funzionali

1. **Latenza**: garantire una latenza medio-bassa. 

2. **Affidabilità**: tasso basso di errore.

3. **Scalabilità**: 
   - architettura serverless: S3, Lambda, Transcribe

4. **Sicurezza**:
   - Comunicazioni crittografate (TLS, MQTT).
   - Autenticazione IAM tramite Cognito Identity Pool.

5. **Usabilità**:
   - Interfaccia semplice adatta anche agli utenti meno esperti.

## 3. Requisiti Hardware

- **Smartphone Android**:
  - OS 12+
  - microfono integrato

- **Modulo ESP32-WROOM-32**

- **Display OLED 0,96'**:
  - controller SSD1306

- **Alimentazione**

## 4. Requisiti Hardware

**4.1 Android**:
 - Linguaggio: Kotlin
 - UI: Jetpack Compose
 - SDK: Amplify Android, AWS IoT Android SDK
 - Plugin: Amplify CLI

**4.2 Cloud**:
 - Amazon IoT Core
 - Amazon S3 Bucket
 - AWS Lambda
 - AWS Cloud Watch
 - Amazon Transcribe
 - Amazon Cognito
 - Amazon IAM

**4.3 ESP32**:
 - Framework: Arduino IDE
 - Librerie:
   - `Wire.h`
   - `Adafruit_SSD1306.h`
   - `WiFi.h`
   - `WiFiClientSecure.h`
   - `PubSubClient.h`
   - `ArduinoJson.h`

## 5. Vincoli e Dipendenze

- **Connessione a Internet stabile**
- **Tempo massimo di registrazione: 4 minuti**

   