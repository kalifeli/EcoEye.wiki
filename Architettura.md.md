# 3. Architettura 

In questa sezione vengono descritti in dettaglio i componenti hardware e software impiegati nel progetto, illustrandone il funzionamento e le modalità di interazione. Per ciascun componente sono fornite spiegazioni tecniche e porzioni di codice, utili a comprendere le funzionalità e le modalità di configurazione.

> Il codice è stato suddiviso in maniera modulare per garantire flessibilità e leggibilità.

## 3.1 Panoramica dei componenti

![77408F68-7688-4CFA-898E-869F3950C40A_1_201_a](https://github.com/user-attachments/assets/6a3d3f96-0a1f-4fb7-8707-748b1ce88dd3)

1. **App Android** (Kotlin + Compose)
2. **Modulo ESP32-WROOM-32** (WiFi + OLED)
3. **AWS Cloud**:
   - AWS IoT Core
   - AWS S3
   - AWS Lambda
   - Amazon Transcribe
   - AWS IAM

## 3.2 App Android

### 3.2.1 Introduzione

EcoEye Glasses si interfaccia con un'applicazione Android che consente di:
* Registrare flussi audio dal microfono
* Salvare il file audio in formato `.m4a` nello storage privato dello smartphone
* Interfacciarsi con il servizio S3
* usufruire di messaggi pre-composti per una comunicazione veloce e semplice
* comunicare utilizzando il protocollo MQTT

### 3.2.2 Architettura a Blocchi

1. **UI(Jetpack Compose)**
 * Schermata Home (`Home Screen`)
   * Pulsante per avviare e interrompere la registrazione
   * Griglia di messaggi rapidi
2. **Logica di registrazione**: la classe `AudioRecorderManager` gestisce la registrazione audio dal microfono del dispositivo e l'upload su AWS S3.
3. **ViewModel MQTT**: gestisce connessione, stato e pubblicazione dei JSON.
4. **Messaggi Rapidi**: la classe Enum `QuickMessage​` rappresenta una lista tipizzata di frasi utili alla comunicazione quotidiana.
5. **Verifica e Richiesta Permessi**: la classe `MainActivity` contiene la funzione per la verifica e la richiesta dei permessi e la configurazione del servizio Amplify.

#### UI (Jetpack Compose)

La **Home** rappresenta l'unica schermata dell'applicazione e incapsula:
* Una sezione per registrare il parlato: questa funzionalità è permessa dall'utilizzo di un _bottone_ con l'icona di un _microfono_. La registrazione viene avviata solo in caso di connessione ad internet.
  * con un solo click sul bottone si _inizia la registrazione_
  * con un ulteriore click si _interrompe_ il processo di _registrazione_

Una griglia a due colonne introduce all'utente la sezione **Messaggi Rapidi**. Tale porzione di UI mette a disposizione uno strumento utile all'utente per _velocizzare_ la _comunicazione_. L'interfaccia può essere scrollata grazie alla funzione `LazyVerticalGrid`, permettendo all'utente di selezionare _risposte immediate_ o _domande_ da porre alla persona non udente.

#### Logica di registrazione

La classe `AudioRecorderManager` contiene la logica di registrazione del parlato, il salvataggio locale della registrazione e il successivo caricamento su un bucket S3. 

Il framework Android mette a disposizione la classe `MediaRecorder` per acquisire e codificare una serie di formati audio e video.
Nel seguente progetto tale classe è stata utilizzata per:
* permettere l'acquisizione dell'audio dal microfono del dispositivo Android
* salvare l'audio 

Per usufruire del microfono dello smartphone è necessario includere il seguente permesso nel file `Manifest`:

```
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

Tale permesso deve essere concesso dall'utente in fase di esecuzione dell'applicazione. L'utente può scegliere, attraverso un banner, se concedere l'autorizzazione all'uso del microfono o meno. Questo processo è necessario in quanto si sta richiedendo l'accesso ad una risorsa pericolosa per la privacy dell'utente.

Per utilizzare le funzionalità di tale classe, iniziamo creandone un'istanza.

```kotlin
recorder = MediaRecorder().apply {
            setAudioSource(MediaRecorder.AudioSource.MIC) // indichiamo la sorgente dell'audio: in questo caso utilizzeremo il microfono
            setOutputFormat(MediaRecorder.OutputFormat.MPEG_4) // indichiamo il formato dell'audio generato 
            setAudioEncoder(MediaRecorder.AudioEncoder.AAC) // indichiamo l'utilizzo di una codifica AAC (codifica avanzata)
            setOutputFile(outputFile!!.absolutePath) // indichiamo il percorso del file di output
            prepare() // completiamo l'inizializzazione
        }
```
Osserviamo ora nel dettaglio le funzionalità offerte dalla classe `AudioRecorderManager`
* `startRecording()`: Avvia la registrazione audio.
  * Crea un file univoco in filesDir con suffisso .m4a
  * Configura MediaRecorder con sorgente MIC, formato MPEG_4 e codifica AAC
  * Prepara e avvia la cattura audio (`start()`).
  
    ```kotlin
    fun startRecording(){
        val file = File(context.filesDir, "file_${System.currentTimeMillis()}.m4a")
        outputFile = file
        recorder = MediaRecorder().apply {
            setAudioSource(MediaRecorder.AudioSource.MIC)
            setOutputFormat(MediaRecorder.OutputFormat.MPEG_4)
            setAudioEncoder(MediaRecorder.AudioEncoder.AAC)
            setOutputFile(outputFile!!.absolutePath)
            prepare()
            start()
        }
    }
    ```
 
* `stopRecording()`: Termina la registrazione audio e avvia l'upload del file su S3.
   * Ferma(`stop()`) e rilascia il MediaRecorder (`release()`)
   * Verifica che il file sia stato inizializzato
   * Chiama `uploadFile()` per inviare il file al bucket S3
     ```kotlin
     fun stopRecording(){
        // Ferma e rilascia il recorder, se esiste
        recorder?.apply {
            stop()
            release()
        }
        recorder = null

        // Verifica che sia presente un file di output
        val file = outputFile
        if(file == null){
            Log.e("AudioRecorderManager", "stopRecording chiamato senza startRecording")
            return
        }

        // Upload asincrono del file audio
        outputFile?.let { uploadFile(it) }
     }
     ```


* `uploadFile()`: Carica il file audio specificato su AWS S3 utilizzando Amplify Storage.
   * Genera una chiave univoca nel bucket (prefisso "uploads/")
   * Gestisce callback di successo ed errore con log
     ```kotlin
     private fun uploadFile(outputFile: File){
        val key = "uploads/${outputFile.name}"
        Amplify.Storage.uploadFile(
            key,
            outputFile,
            { Log.i("Amplify", "File audio caricato correttamente")},
            {Log.e("Amplify","Caricamento File fallito", it)}
        )
     }
     ```
  L'applicazione Android comunica con i servizi AWS attraverso **Amplify**, un servizio di Amazon Web Service che ho sfruttato per : 
   * Collegare la mia app  al bucket S3.
   * Gestire in automatico i permessi di accesso (chi può leggere o scrivere).
   * Eseguire l’upload con pochissime righe di codice.
  
  **Amplify CLI** è un interfaccia a linea di comando, messa a disposizione da Amplify, utile per:
   * inizializzare il progetto (`amplify init`),
   * configurare il progetto (`amplify configure`),
   * aggiungere delle funzionalità: autenticazione (`amplify and auth`) e lo storage (`amplify add storage`).

  > il servizio CLI “costruisce” e “mantiene” l' infrastruttura _serverless_ in AWS.

  Le **Librerie di Amplify** mi hanno fornito API di alto livello da integrare nel codice per "parlare" con le risorse AWS già create dal CLI. In particolare ho sfruttato:
   * `libs.core` : libreria di base di amplify che gestisce il caricamento dei diversi plugin. Permette inoltre l'inizializzazione di     Amplify all'avvio dell'app. 
   * `libs.aws.auth.cognito`: fornisce il plugin `Auth` per Amplify.
   * `libs.aws.storage.s3`: fornisce il plugin `Storage` per Amplify, che incapsula le interazioni con S3.

Vedremo nel paragrafo dedicato al cloud i dettagli sul funzionamento di questi servizi.

#### MqttViewModel

Se la classe `AudioRecorderManager` si comporta come una Repository che si interfaccia "direttamente" con i servizi AWS, l'`MqttViewModel` contiene l'intera logica per la comunicazione tramite WiFi e comunica sia con la UI che con la Repository garantendo:
  * modularità,
  * scalabilità,
  * separation of concerns.

La classe mette a disposizione i seguenti metodi:
  * `startRecording()`
  * `stopRecording()`
  * `connectAWS()`
  * `publishAWS()`

In questo file lavoreremo con le seguenti classi:
  * `AWSIotMqttManager(clientID, endpoint)` : si occupa di gestire la comunicazione MQTT
  * variabile `isConnected`: indica lo stato della connessione al broker MQTT (AWS IoT)
  * variabile `credentialProvider`: istanza della classe `CognitoCachingCredentialsProvider`. Fornisce le credenziali temporanee di AWS attraverso Cognito.

Di seguito riporterò la spiegazione relativa a quelle funzionalità che non sono state già descritte.

* `connectAWS()` : la funzione si occupa di stabilisce la connessione con il servizio AWS IoT Core. 
   * Vengono utilizzate le credenziali di autenticazione fornite da AWS Cognito. 
   * Lo stato della connessione viene monitorato tramite Log che indicano situazioni di successo, fallimento o nuovi tentativi nella connessione al servizio. 
   * Infine la variabile `isConnected` viene utilizzata per memorizzare lo stato della connessione. La UI in questo modo può conoscere in ogni istante se il dispositivo è riuscito ad accedere al servizio, mettendo a disposizione le varie funzionalità.

      ````kotlin
      fun connectAWS(){
        mqttManager.connect(credentialProvider) { status, throwable ->
            when (status) {
                AWSIotMqttClientStatusCallback.AWSIotMqttClientStatus.Connected -> {
                    Log.i("MQTT","Connesso ad AWS IoT")
                    _isConnected.value = true
                }
                AWSIotMqttClientStatusCallback.AWSIotMqttClientStatus.ConnectionLost -> {
                    Log.w("MQTT","Connessione persa", throwable)
                    _isConnected.value = false
                }
                AWSIotMqttClientStatusCallback.AWSIotMqttClientStatus.Reconnecting -> {
                    Log.i("MQTT","Riconnessione in corso")
                    _isConnected.value = false
                }
                else -> {
                    Log.i("MQTT","Stato MQTT: $status")
                }
            }
        }
      }
      ````
* `publishAWS()`: Pubblica un JSON contenente la trascrizione sul topic MQTT. In particolare:
   * Definisce la struttura del payload JSON 
   * Utilizza `mqttManager` e il metodo `mqttManager.publishString(formato, topic, QoS)`per pubblicare la stringa.

   ```kotlin
   fun publishAWS(testo: String){
        // Costruzione del payload JSON
        val json = JSONObject()
            .put("transcription", testo)
            .toString()

        try {
            mqttManager.publishString(
                json,
                AWS_IOT_SUBSCRIBE_TOPIC,
                AWSIotMqttQos.QOS0
            )
            Log.i("MQTT","Messaggio pubblicato: $json")
        } catch (e: Exception) {
            Log.e("MQTT","Errore publishString", e)
        }
   }
   ```

## 3.3 Modulo ESP32-WROOM-32 (WiFi + OLED)

### 3.3.1 Display OLED 0.96'

<img src="https://github.com/user-attachments/assets/a5c77bc9-cb80-478a-8cbd-2ac6700e3eac" width="400" height="300">

#### Introduzione 

Il display OLED viene utilizzato per visualizzare all'utente finale il risultato della trascrizione. Per poter interagire con il display viene utilizzata l'interfaccia I2C. L'I2C è un bus sincrono seriale master-slave a due fili pensato per collegare dispositivi a corto raggio.
Abbiamo quindi bisogno di solamente due linee di comunicazione:
- SDA(Serial Data Line): linea dedicata alla trasmissione dei dati.
- SCL(Serial Clock Line): linea dedicata alla sincronizzazione (clock).

L'I2C lavora secondo la logica master-slave: il microcontrollore funge da master, decide quando e con chi comunicare, mentre il display da slave.

Il funzionamento e l'interazione tra il display e altri moduli è permessa grazie all'utilizzo di un controller, l'SSD1306, il quale gestisce l'interfaccia di comunicazione I2C e la trasformazione dei dati in segnali elettrici per accendere i pixel del display.

#### Funzionamento 

Per prima cosa occorre effettuare il collegamento fisico tra il display e il microcontrollore:
![Screenshot 2025-04-16 alle 11 40 52](https://github.com/user-attachments/assets/6484dc3a-1e19-47c2-b318-d67074a187b3)

Ecco i passaggi fondamentali che ho utilizzato per interfacciarmi con il display nel mio progetto:
1. Inizializzazione del bus I2C
2. Invio di comandi di setup: invio di byte speciali che dicono al controller come comportarsi. (es. accendi il display, imposta il cotrasto)
3. Scrittura dei dati.

E' necessario recarsi su Arduino IDE e installare alcune librerie necessarie per comunicare con tale modulo. Nel particolare ci occorrono:
- ```Adafruit_GFX.h ```e```Adafruit_SSD1306.h```: per effettuare operazioni sul display.
- ```Wire.h```: per utilizare l'interfaccia I2C.

Per inizializzare il display occorre prima creare un oggetto della classe `Adafruit_SSD1306` e successivamente chiamare la funzione di inizializzazione `begin(vcs, addr);`. Ecco i parametri da passare alla funzione per l'inizializzazione:
- vcs: si passa solitamente SSD1306_SWITCHCAPVCC che genera il voltaggio del display dalla sorgente 3.3V
- addr: l'indirizzo I2C del display. Ogni dispositivo collegato al bus ha un indirizzo unico a 7 bit. Questo permette al master (microcontrollore) di sapere a chi inviare i dati. Generalmente l'indirizzo corretto è 0x3C. In ogni caso si può verificare quello corretto con uno sketch di test.

La libreria `Adafruit_SSD1306.h` mette a disposizione funzioni per gestire la visualizzazione del testo sul display.

Il seguente snippet di codice mostra l'inizializzazione del display e una funzione per aggiornare il contenuto visualizzatile.

Ho introdotto la funzionalità di scorrimento orizzontale del testo nel caso in cui il messaggio da visualizzare sia troppo lungo.

```cpp
Adafruit_SSD1306 display(SCREEN_WIDTH,SCREEN_HEIGHT, &Wire, OLED_RESET);

void setupDisplay() {
  messaggioRapido = "";
  Wire.begin();
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("SSD1306 init failed");
    while(true) delay(100);
  }
  display.clearDisplay();
  display.display();
}

void updateDisplay(const char* message) {
  //Preparazione del display
  display.clearDisplay();
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);
  display.setTextWrap(false);

  // Misura il bounding box del testo
  int16_t  x0, y0;
  uint16_t w,  h;
  display.getTextBounds(message, 0, 0, &x0, &y0, &w, &h);

  // Se il testo entra tutto nello schermo, viene mostrato al centro
  if (w <= SCREEN_WIDTH) {
    int16_t cx = (SCREEN_WIDTH  - w) / 2;  // centro orizzontale
    int16_t cy = (SCREEN_HEIGHT - h) / 2;  // centro verticale
    display.setCursor(cx, cy);
    display.println(message);
    display.display();
    return;
  }

  //Altrimenti scrolla orizzontalmente
  const int totalScroll = w + SCREEN_WIDTH;   // pixel totali da percorrere
  const uint16_t delayMs = 100;               // ms tra uno step e l’altro

  for (int offset = 0; offset < totalScroll; offset++) {
    display.clearDisplay();
    // posiziona il testo in modo che scorra
    display.setCursor(SCREEN_WIDTH - offset, (SCREEN_HEIGHT - h) / 2);
    display.println(message);
    display.display();
    delay(delayMs);
  }
}
```

### 3.3.2 Connessione ai servizi

In questa sezione descriviamo le funzionalità implementate per permettere al dispositivo ESP32 di stabilire una connessione sicura a Internet tramite WiFi e successivamente connettersi al servizio AWS IoT Core. Questi passaggi sono fondamentali per abilitare la comunicazione tra il dispositivo e il cloud, permettendo così la pubblicazione e la ricezione di messaggi IoT.

La procedura di connessione è divisa in tre fasi principali:
* Connessione alla rete WiFi
* Configurazione della sicurezza con certificati TLS
* Connessione al broker MQTT di AWS IoT Core

#### Connessione alla rete WiFi

Per poter accedere a servizi web, la prima cosa da fare è connettere l'ESP32 alla rete WiFi
Utilizzeremo la libreria `#include <WiFi.h>` che ci permette di:
* Gestire la modalità operativa del microcontrollore (WiFi.mode(WIFI_STA)). In questa modalità, il dispositivo di comporta come un client che si collega ad un Access Point esistente nel network. 
* Disconnettere eventuali connessione WiFi residue (`WiFi.disconnect()`)
* Avviare la connessione a una rete WiFi specifica utilizzando le credenziali definite (`WiFi.begin(WIFI_SSID, WIFI_PASSWORD)`).

La funzione `WiFi.status()` è utile per monitorare lo stato della connessione. Sfruttare questo metodo insieme ad un costrutto while ci permette di attendere quei secondi necessari per stabilire una connessione.

```cpp
  while(WiFi.status() != WL_CONNECTED) {
    Serial.print(".");
    delay(500);
    yield();
  } 
```

* Il codice attende (while(WiFi.status() != WL_CONNECTED)) che il modulo WiFi si colleghi alla rete, stampando progressivamente dei punti per indicare l'attesa.

Viene utilizzata la funzione `yield()` per evitare che l'ESP32 venga resettato durante l'attesa prolungata.

Una volta stabilita la connessione, viene stampato un messaggio di conferma sulla console seriale.

#### Configurazione della sicurezza con certificati TLS

Dopo aver stabilito la connessione WiFi, il dispositivo deve garantire una comunicazione sicura con il server AWS IoT. Per tale scopo è stato utilizzato il protocollo TLS.

Occorre configurare dei certificati, affinché sia il client che il server possano dimostrare la loro identità.:
* CA Certificate (`net.setCACert(AWS_CERT_CA)`): serve per verificare l'identita del server con cui vogliamo comunicare.
* Client Certificate (net.setCertificate(AWS_CERT_CRT)): È il certificato che identifica il dispositivo ESP32 verso il server AWS IoT.
* Private Key (net.setPrivateKey(AWS_CERT_PRIVATE)): È la chiave privata associata al certificato del dispositivo, necessaria per stabilire una connessione sicura e autenticata.

```cpp
  net.setCACert(AWS_CERT_CA);
  net.setCertificate(AWS_CERT_CRT);
  net.setPrivateKey(AWS_CERT_PRIVATE);
```

#### Connessione al broker MQTT di AWS IoT Core

Dopo aver configurato la sicurezza, il dispositivo:

* Imposta il server MQTT, specificando l'endpoint e la porta : `client.setServer(AWS_IOT_ENDPOINT, 8883);`
* Imposta il gestore dei messaggi: `client.setCallback(messageHandler);`
* Inizia il tentativo di handshake con il server
* Monitora e attende lo stabilimento della connessione con il server sfruttando un meccanismo con timeout basato su tentativi. Se dopo 10 tentativi di connessione, il dispositivo non risulta connesso, stampa un messaggio di avviso sul monitor seriale e termina l'esecuzione della procedura.

```cpp
unsigned int tentativi = 0;
  while (!client.connect(THINGNAME) && tentativi < 10) {
    Serial.print(".");
    tentativi++;
    delay(200);
    client.loop();  
    yield();
  }

  if(!client.connected()){
    Serial.println("Impossibile connettersi ad AWS IoT!");
    return;
  }
```
Se invece la connessione riesce, il dispositivo si sottoscrive ad un topic MQTT (`client.subscribe(AWS_IOT_SUBSCRIBE_TOPIC);`)

La gestione dei messaggi che il dispositivo osserva sul topic sottoscritto, è affidata alla funzione `messageHandler()` progettata per:
* ricevere il top del messaggio
* ricevere il contenuto del messaggio (payload)
* interpretare il payaload come JSON
* estrarre l'informazione desiderata dal JSON
* Aggiornare il display con il contenuto della trascrizione

```cpp
void messageHandler(char* topic, byte* payload, unsigned int length) {
  Serial.print("incoming: ");
  Serial.println(topic);

  StaticJsonDocument<200> doc;
  deserializeJson(doc, payload, length);
  const char* message = doc["transcription"];
  updateDisplay(message);
}
```

## 3.4 AWS Cloud

Questa sezione descrive i servizi AWS utilizzati nel progetto, il processo di configurazione e il modo in cui sono stati integrati per raggiungere gli obiettivi prefissati.

> **Nota**: Oltre a fornire una breve spiegazione di come sono stati utilizzati, nei prossimi paragrafi verranno descritti i permessi e le regole associate ad ogni componente.

Una regola permette di definire le azioni che possono essere compiute su una specifica risorsa.
Ogni risorsa in AWS viene identificata univocamente da un "arn" (Amazon Resource Name).

### 3.4.1 AWS Iot Core

AWS IoT Core è il servizio AWS che consente ai dispositivi connessi di comunicare in modo sicuro e affidabile con il cloud.

* È stato creato un "Thing" che rappresenta logicamente il dispositivo ESP32 nel cloud AWS.
* Sono stati generati certificati client e chiavi private.
* Sono state configurate le policy IoT che autorizzano il dispositivo a pubblicare e sottoscrivere topic MQTT specifici.

### 3.4.2 AWS S3

S3 è un servizio di archiviazione oggetti che offre scalabilità, disponibilità dei dati e  sicurezza, che ho utilizzato per immagazzinare i file audio prodotti da `MediaRecorder` e le successive trascrizioni del parlato. Per separare le responsabilità e garantire modularità ho creato due bucket distinti:

| Nome                  | Ruolo                                                    |
|---------------------- |----------------------------------------------------------|
| ecoeye-input-bucket   | Contiene i file audio `.m4a` che devono essere trascritti| 
| ecoeye-output-bucket  | Contiene I file JSON che contengono la trascrizione.     |


#### Bucket di input
Questo bucket ospita i file audio in formato `.m4a`.
Questi file rappresentano le sorgenti da utilizzare come input per i processi di trascrizione automatica avviati tramite Amazon Transcribe.

* I file vengono caricati automaticamente nel bucket una volta he lente ha interrotto la registrazione del parlato nell'app Android.
* Amazon Transcribe accede a questi file per avviare il processo di trascrizione.

```json
{
  "Effect": "Allow",
  "Action": [
    "s3:ListBucket",
    "s3:GetObject"
  ],
  "Resource": [
    "arn:aws:s3:::ecoeye-input-bucket",
    "arn:aws:s3:::ecoeye-input-bucket/*"
  ]
}
```
In particolare:
* ListBucket: permette di elencare il contenuto del bucket.
* GetObject: consente di leggere i file audio presenti.

#### Bucket di output

Questo bucket raccoglie i risultati della trascrizione generati da Amazon Transcribe.
Ogni file JSON contiene la trascrizione del parlato rilevato nel file audio di origine, strutturato con campi specifici come "transcription", che contiene il testo convertito.

```json
{
  "Effect": "Allow",
  "Action": [
    "s3:GetObject"
  ],
  "Resource": "arn:aws:s3:::ecoeye-transcription-output/*"
},
{
   "Sid": "OutputBucketWriteObjects"
   "Effect": "Allow",
   "Action": [
     "s3:PutObject"
   ],
    "Resource": [
      "arn:aws:s3:::ecoeye-transcription-output/*"
   ]
}
```
* s3:PutObject: permesso necessario per poter introdurre un nuovo oggetto, nel mio caso la trascrizione prodotta da Amazon Trascribe.
* s3:GetObject: permesso necessario per poter scaricare o utilizzare un oggetto presente nel bucket. In particolare è stato fondamentale in una lambda per estrarre il testo trascritto da un campo del file json. Infatti l'unica informazione a noi necessaria è proprio questa.

### 3.4.3 Amazon Trascribe

Amazon Transcribe è il servizio AWS che consente di trasformare registrazioni audio in testo scritto in modo automatico. 

Amazon Transcribe offre diversi modi per convertire file audio in testo.
Il Transcription Job è una modalità in cui l'utente invia un file audio statico (tipicamente su un bucket S3) e avvia un "lavoro di trascrizione" che AWS processa asincronamente.

* **Configurazione e avvio**:
  * il "job" viene avviato utilizzando l'API `StartTranscriptionJob`
  * Viene specificato come input un file .m4a nel bucket `ecoeye-input-bucket`.
  * Viene specificato il bucket di destinazione `eocene-output-bucket`
* **Elaborazione**: AWS mette prima in cosa e poi elabora il file
* **Output**: alla fine del processo di trascrizione salva il file json nel bucket di output.

Il file JSON contiene:
1. La trascrizione del parlato
2. Punteggi di confidenza sulla trascrizione delle parole

Ci sono vantaggi nell'utilizzo di questa modalità di trascrizione:
* semplicità
* scalabilità
* adatto per file audio che possono arrivare fino a qualche ora

Ma anche dei svantaggi significativi:
* latenza
* limite nella dimensione dei file
* File statici obbligatori
* meno controllo su eventi intermedi

### 3.4.4 Amazon Lambda

#### TranscribeHandler

Per automatizzare il processo di avvio della trascrizione, è stata sviluppata una funzione AWS Lambda utilizzando il linguaggio Python.
Questa funzione viene attivata automaticamente ogni volta che un nuovo file audio viene caricato nel bucket S3 di input.

La funzione Lambda è responsabile di:
* Ricevere l'evento di creazione oggetto su S3.
* Avviare un Transcription Job utilizzando Amazon Transcribe.
* Specificare il file di input e il bucket di output per salvare il risultato della trascrizione.

```python
import json 
import boto3 #libreria per interagire con diversi servizi tra cui AWS
import uuid #libreria per la generazione di un codice univoco

def lambda_handler(event, context):
    
    # Estrai il nome del bucket e il nome del file dall'evento S3
    try:
        bucket = event['Records'][0]['s3']['bucket']['name']
        key = event['Records'][0]['s3']['object']['key']
    except Exception as e:
        print("Errore nell'estrazione dei dati S3: ", e)
        return {"statusCode": 400, "body": "Evento malformato"}
    
    # l'URI del file in S3 che specifica la sua posizione
    media_file_uri = f's3://{bucket}/{key}'
    print("Media file URI:", media_file_uri)
    
    # Configurazione del client Transcribe
    transcribe = boto3.client('transcribe')
    
    # Genera un nome univoco per il job di trascrizione
    job_name = "TranscriptionJob-" + str(uuid.uuid4())
    
    try:
        response = transcribe.start_transcription_job(
            TranscriptionJobName=job_name,
            Media={'MediaFileUri': media_file_uri},
            MediaFormat='m4a', 
            LanguageCode='it-IT',
            OutputBucketName='ecoeye-transcription-output'  # Utilizzo due bucket: qui introduco il nome del bucket di output creato
        )
        print("Transcription job started:", job_name)
    except Exception as e:
        print("Errore nell'avviare il job di trascrizione:", e)
        return {"statusCode": 500, "body": json.dumps("Errore nella trascrizione")}
    
    return {
        'statusCode': 200,
        'body': json.dumps('Job di trascrizione avviato con successo: ' + job_name)
    }
```

Nella sezione "Configurazioni" è stato necessario impostare:
* **Trigger**: alla creazione di un nuovo oggetto nel bucket di input viene avvia la funzione lambda
* Definizione delle **autorizzazioni** sulle risorse:
  | Risorsa            | Operazioni                                |
  |--------------------|-------------------------------------------|
  |ecoeye-input-bucket | ListBucket, ListBucket                    |
  |ecoeye-output-bucket| PutObject                                 |
  |tutte le risorse    | StartTranscriptionJob, GetTranscriptionJob,CreateLogGroup, CreateLogStream , PutLogEvents| 

  > Tutte queste autorizzazioni sono state prese da _EcoEyeLambdaPolicy_ definita e vista in precedenza

#### PublishHandler

Per automatizzare il processo di estrazione e della pubblicazione su un topic MQTT del testo trascritto, è stata sviluppata una funzione AWS Lambda utilizzando il linguaggio Python.
Questa funzione viene attivata automaticamente ogni volta che un nuovo file JSON viene caricato nel bucket S3 di output.

```python
import json
import boto3
 
def lambda_handler(event, context):
    bucket_out = event['Records'][0]['s3']['bucket']['name']
    key_out = event['Records'][0]['s3']['object']['key']

    # Creazione di un client S3
    s3 = boto3.resource('s3') 

    #Lettura del file JSON
    try:
        object = s3.Object(bucket_out, key_out) # rappresenta un ogggetto Amazon Simple Storage Service (S3)
        body = object.get()['Body'].read().decode('utf-8')
        data = json.loads(body)
        print(data)
    except Exception as e:
        print("Errore nella lettura del file da S3. Errore:", e)
        return {
            'statusCode': 500,
            'body': json.dumps('Errore nella lettura del file da S3')
        }

    #Estrazione del testo trascritto
    try:
        trascrizione = data['results']['transcripts'][0]['transcript']
    except Exception as e:
        print("Errore nell'estrazione del testo trascritto. Errore:", e)
        return {
            'statusCode': 500,
            'body': json.dumps('Errore nell\'estrazione del testo trascritto')
        }
    # Log del testo prelevato dal file
    print("Testo trascritto:", trascrizione)

    iot_data = boto3.client('iot-data', region_name='eu-central-1')
    topic = "esp32/trascrizione/out"
    try:
        iot_data.publish(
            topic=topic,
            payload=json.dumps({"transcription": trascrizione}),
            qos=1  #  QoS 1 garantisce che il messaggio sia consegnato almeno una volta
        )
        print("Messaggio pubblicato su IoT Core:", topic)
    except Exception as e:
        print("Errore nell'invio del messaggio su IoT Core:", e)
        return {"statusCode": 500, "body": "Errore nell'invio del messaggio su IoT Core"}
    
    return {
        'statusCode': 200,
        'body': json.dumps("Trascrizione pubblicata con successo!")
    }
``` 

Nella sezione "Configurazioni" è stato necessario impostare:
* **Trigger**: alla creazione di un nuovo oggetto nel bucket di output viene avvia la funzione lambda
* Definizione delle **autorizzazioni** sulle risorse:
  | Risorsa            | Operazioni                                |
  |--------------------|-------------------------------------------|
  |ecoeye-output-bucket| GetObject                                 |
  |topic MQTT di output| iot:Publish| 
  |Cloud Watch|logs:CreateLogGroup,  logs:CreateLogStream, logs:PutLogEvents|
  
  >  Tutte queste autorizzazioni sono state prese da _AWSLambdaBasicExecutionRole_

### 3.4.5 AWS Cognito

AWS Cognito è il servizio gestito da Amazon per gestire l'autenticazione, l'autorizzazione e la gestione degli utenti in applicazioni web e mobili.

In questo progetto, Cognito è stato utilizzato per:

Garantire che solo dispositivi o utenti autorizzati potessero accedere ai servizi AWS (ad esempio, connettersi ad AWS IoT o avviare una Lambda).
Ottenere credenziali AWS temporanee sicure senza esporre chiavi sensibili nell'applicazione.

È stato configurato un Identity Pool per ottenere credenziali temporanee AWS.
Il dispositivo richiede in modo diretto a Cognito delle credenziali temporanee.
Queste credenziali sono poi usate per:
* Connettersi ad AWS IoT Core.
* Accedere a S3 (per caricare o scaricare file).
* Interagire con altri servizi protetti AWS.

