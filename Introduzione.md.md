# Introduzione

## Contesto e motivazione
Le migliori innovazioni nascono dal desiderio di abbattere barriere reali. Per me, questa barriera è stata la difficoltà di comunicazione con mio nonno, diventato completamente sordo a causa di una malattia rara e impossibilitato a recuperare l’udito con le tecnologie oggi disponibili.  

EcoEye nasce proprio da questa esperienza personale: vogliamo mettere a disposizione delle persone non udenti uno strumento semplice e immediato, in grado di trasformare in tempo reale il parlato in testo, direttamente davanti ai loro occhi.  

## Panoramica del progetto
EcoEye è un prototipo che combina mobile, IoT e Cloud:
- **App Android**  
  - Sviluppata in Kotlin con Jetpack Compose  
  - Registra flussi audio continui dal microfono  
  - Carica file `.m4a` su **Amazon S3** via Amplify  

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
 
![Schema_Funzionamento_EcoEye drawio](https://github.com/user-attachments/assets/34d50a19-cb4a-4e24-aec9-d5402cb89560)


