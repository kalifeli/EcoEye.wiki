# Architettura 

In questa sezione vengono descritti in dettaglio i componenti hardware e software impiegati nel progetto, illustrandone il funzionamento e le modalità di interazione. Per ciascun componente sono fornite spiegazioni tecniche e porzioni di codice, utili a comprendere le funzionalità e le modalità di configurazione.
![Screenshot 2025-04-16 alle 11 41 37](https://github.com/user-attachments/assets/a5c77bc9-cb80-478a-8cbd-2ac6700e3eac)

Il codice è stato suddiviso in maniera modulare per garantire flessibilità e leggibilità.

## Panoramica dei componenti

1. **App Android** (Kotlin + Compose)
2. **Modulo ESP32-WROOM-32** (WiFi + OLED)
3. **AWS Cloud**:
   - AWS IoT Core
   - AWS S3
   - AWS Lambda
   - Amazon Transcribe
   - AWS IAM

## 1. App Android

### 1.1 Introduzione

EcoEye Glasses si interfaccia con un'applicazione Android che consente di:
* Registrare flussi audio dal microfono
* Salvare il file audio in formato `.m4a` nello storage privato dello smartphone
* Interfacciarsi con il servizio S3
* usufruire di messaggi pre-composti per una comunicazione veloce e semplice
* comunicare utilizzando il protocollo di comunicazione MQTT

### 1.2 Architettura a Blocchi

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
 - con un solo click sul bottone si _inizia la registrazione_
 - con un ulteriore click si _interrompe_ il processo di _registrazione_

Una griglia a due colonne introduce all'utente la sezione **Messaggi Rapidi**. Tale porzione di UI mette a disposizione dell'utente dei messaggi rapidi utili all'utente per _velocizzare_, nei casi più semplici, la _comunicazione_. L'interfaccia può essere scrollata grazie alla funzione `LazyVerticalGrid`, permettendo all'utente di selezionare _risposte immediate_ o _domande_ da porre alla persona non udente.

#### Logica di registrazione

La classe `AudioRecorderManager` contiene la logica di registrazione del parlato, il salvataggio locale della registrazione e il successivo caricamento su un bucket S3. 

Il framework Android mette a disposizione la classe `MediaRecorder` per acquisire e codificare una serie di formati audio e video.
Nel seguente progetto tale classe è stata utilizzata per:
* permettere l'acquisizione dell'audio dal microfono del dispositivo Android
* salvare l'audio 

Per usufruire del microfono dello smartphone è necessario includere il seguente permesse nel file `Manifest`:

```
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

Tale permesso deve essere concesso dall'utente in fase di esecuzione dell'applicazione. L'utente può scegliere, attraverso un banner, se concedere l'autorizzazione all'uso del microfono o meno. Questo processo è necessario in quanto si sta richiedendo l'accesso ad una risorsa pericolosa per la privacy dell'utente.










## 2. Display OLED 0.96'

### 2.1 Introduzione 

Il display OLED viene utilizzato per visualizzare all'utente finale il risultato della trascrizione. Per poter interagire con il display viene utilizzata l'interfaccia I2C. L'I2C è un bus sincrono seriale master-slave a due fili pensato per collegare dispositivi a corto raggio.
Abbiamo quindi bisogno di solamente due linee di comunicazione:
- SDA(Serial Data Line): linea dedicata alla trasmissione dei dati.
- SCL(Serial Clock Line): linea dedicata alla sincronizzazione (clock).

L'I2C lavora secondo la logica master-slave: il microcontrollore funge da master, decide quando e con chi comunicare, mentre il display da slave.

Il funzionamento e l'interazione tra il display e altri moduli è permessa grazie all'utilizzo di un controller, l'SSD1306, il quale gestisce l'interfaccia di comunicazione I2C e la trasformazione dei dati in segnali elettrici per accendere i pixel del display.

### 1.2 Funzionamento 

Per prima cosa occorre effettuare il collegamento fisico tra il display e il microcontrollore:
![Screenshot 2025-04-16 alle 11 40 52](https://github.com/user-attachments/assets/6484dc3a-1e19-47c2-b318-d67074a187b3)

Ecco i passaggi fondamentali che ho utilizzato per interfacciarmi con il display nel mio progetto:
1. Inizializzazione del bus I2C
2. Invio di comandi di setup: invio di byte speciali che dicono al controller come comportarsi. (es. accendi il display, imposta il cotrasto)
3. Scrittura dei dati.

#### 1.2.1 Collegamenti Software

E' necessario recarsi su Arduino IDE e installare alcune librerie necessarie per comunicare con tale modulo. Nel particolare ci occorrono:
- ```Adafruit_GFX.h ```e```Adafruit_SSD1306.h```: per effettuare operazioni sul display.
- ```Wire.h```: per utilizare l'interfaccia I2C.

Per inizializzare il display occorre prima creare un oggetto della classe `Adafruit_SSD1306` e successivamente chiamare la funzione di inizializzazione `begin(vcs, addr);`. Ecco i parametri da passare alla funzione per l'inizializzazione:
- vcs: si passa solitamente SSD1306_SWITCHCAPVCC che genera il voltaggio del display dalla sorgente 3.3V
- addr: l'indirizzo I2C del display. Ogni dispositivo collegato al bus ha un indirizzo unico a 7 bit. Questo permette al master (microcontrollore) di sapere a chi inviare i dati. Generalmente l'indirizzo corretto è 0x3C. In ogni caso si può verificare quello corretto con uno sketch di test.

La libreria `Adafruit_SSD1306.h` mette a disposizione funzioni per gestire la visualizzazione del testo sul display.

Il seguente snippet di codice mostra l'inizializzazione del display e una funzione per aggiornare il contenuto visualizzatile.

Ho introdotto la funzionalità di scorrimento orizzontale del testo nel caso in cui il messaggio da visualizzare sia troppo lungo.

```c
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





