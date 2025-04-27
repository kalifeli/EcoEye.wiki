# 4. Testing e Debugging

Durante lo sviluppo del progetto, sono state adottate diverse tecniche di testing e debugging per monitorare il corretto funzionamento delle componenti distribuite tra dispositivo mobile, microcontrollore ed ecosistema cloud AWS.

## 4.1 Lato Android (App mobile)

Per il debug dell'applicazione Android sviluppata in Kotlin, è stata utilizzata la libreria Log fornita dall'SDK Android.

I log sono stati visualizzati in Android Studio, nella finestra Logcat, per monitorare:
* La connessione dell'app a AWS IoT Core.
* Lo stato della comunicazione MQTT.
* La ricezione dei messaggi di testo trascritto.

> **Nota**: La fase di testing è stata eseguita su un Google Pixel 8a, simulando l'interazione reale dell'utente.

## 4.2 Lato ESP32 (microcontrollore)

Sul dispositivo ESP32, per il monitoraggio in tempo reale è stato utilizzato il Monitor Serial di Arduino IDE, sfruttando la libreria Serial.

Sono state tracciate le informazioni relative:
* lo stato della connessione alla rete
* lo stato della connessione con il broker MQTT
* il ricevimento del testo trascritto sul topic MQTT sottoscritto

## 4.3 Lato Cloud AWS

Per il monitoraggio delle operazioni cloud sono stati utilizzati:
* AWS IoT Core (Sezezione Test MQTT): 
  * test del ricevimento di testo sul topic di output  
* AWS Cloud Watch:
  * Il progresso e lo stato dei Transcription Job di Amazon Transcribe.
  * L’esecuzione dettagliata della funzione Lambda (eventuali errori, output dei log, stato dell'elaborazione).

## 4.4 Errori Comuni Riscontrati

| Errore | Contesto | Causa |
|--------|----------|-------|
|`Impossibile connettersi ad AWS IoT!`|ESP32|Endpoint AWS errato, certificati non corretti, porte bloccate|
|`Errore nell'estrazione del testo trascritto`|Cloud|Permesso `GetObject` non concesso al bucket di output|

>[!IMPORTANT]
> In una prima versione del progetto, era prevista anche l’integrazione della comunicazione BLE (Bluetooth Low Energy), in parallelo all’utilizzo del WiFi e della comunicazione con il Cloud.
>
> L'obiettivo iniziale era permettere:
> 
> * Una comunicazione locale tra il dispositivo e un'app mobile tramite BLE.
> * Una comunicazione remota tramite WiFi e MQTT verso i servizi AWS.
>
> Tuttavia, durante la fase di sviluppo e testing, sono emersi conflitti operativi tra il modulo BLE e la gestione della connessione WiFi/Cloud sull'ESP32.
>
> Nonostante varie ottimizzazioni tentate, non è stato possibile risolvere completamente il problema.
>
> Per garantire maggiore affidabilità e semplicità di gestione, si è quindi deciso di abbandonare la comunicazione BLE e di basare l’intero sistema esclusivamente su:
> 
> * WiFi come mezzo di connessione.
> * MQTT su Cloud (AWS IoT Core) come protocollo principale di comunicazione tra dispositivo e infrastruttura Cloud.
>
> Questa scelta ha permesso di:
> 
> * Migliorare la stabilità della connessione.
> * Semplificare l'architettura del dispositivo.
> * Ottimizzare le risorse hardware a disposizione.


