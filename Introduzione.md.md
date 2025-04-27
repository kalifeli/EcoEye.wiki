# 1. Introduzione

## 1.1 Contesto e motivazione
Le migliori innovazioni nascono dal desiderio di abbattere barriere reali. Per me, questa barriera è stata la difficoltà di comunicazione con mio nonno, diventato completamente sordo a causa di una malattia rara e impossibilitato a recuperare l’udito con le tecnologie oggi disponibili.  

EcoEye nasce proprio da questa esperienza personale: vogliamo mettere a disposizione delle persone non udenti uno strumento semplice e immediato, in grado di trasformare in tempo reale il parlato in testo, direttamente davanti ai loro occhi.  

## 1.2 Panoramica del progetto
EcoEye è un prototipo che combina mobile, IoT e Cloud:
- **App Android**  
  - Sviluppata in Kotlin con Jetpack Compose  
  - Registra flussi audio continui dal microfono  
  - Carica file `.m4a` su Amazon S3 via Amplify  

- **Comunicazione** : una nota importante da fare, sebbene siamo ancora nella sezione "Introduzione", riguarda le metodologie di comunicazione utilizzate.
  * l'applicazione Android e il microcontrollore ESP32 non comunicano mai direttamente, ma lo fanno attraverso la rete.
  * La comunicazione con i servizi web utilizzati, è gestita in maniera sicura e flessibile grazie ad alcuni protocolli:
    * di comunicazione : MQTT
    * di sicurezza: TLS


  >   **Nota**: Nella sezione "Architettura" si inizierà a fare riferimento ad alcuni di questi concetti. Il lettore deve però attendere il sotto-paragrafo dedicato al cloud per comprendere appieno di cosa stiamo parlando.
  

- **Amazon S3**  
  - Due bucket separati:  
    1. **Input** per gli audio `.m4a`  
    2. **Output** per i JSON di trascrizione  
  - Garantisce scalabilità, crittografia e gestione automatica dei file  

- **AWS Lambda**  
  - Funzioni serverless attivate da trigger S3  
  - Ogni funzione gestisce un passaggio diverso (avvio Transcribe, gestione risultati, pubblicazione MQTT)

- **Amazon Transcribe**  
  - Trascrive automaticamente gli audio presenti nel bucket di input  
  - Avviato e controllato via Lambda e trigger S3  
  - Produce risultati JSON con campo `"transcription"`  

- **Amazon IoT Core**  
  - Broker MQTT sicuro (TLS)  
  - Riceve i JSON di trascrizione e li rende disponibili ai client  
  - Comunica con l’ESP32 usando topic MQTT  

- **Modulo ESP32-WROOM-32**  
  - Sottoscrive il topic MQTT di trascrizione  
  - Parsing del JSON con ArduinoJson  
  - Visualizza il testo su display OLED 0,96″ via I2C 
 


