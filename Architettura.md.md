# Architettura 

In questa sezione vengono descritti in dettaglio i componenti hardware e software impiegati nel progetto, illustrandone il funzionamento e le modalità di interazione. Per ciascun componente sono fornite spiegazioni tecniche e porzioni di codice, utili a comprendere le funzionalità e le modalità di configurazione.
![Screenshot 2025-04-16 alle 11 41 37](https://github.com/user-attachments/assets/a5c77bc9-cb80-478a-8cbd-2ac6700e3eac)

Il codice è stato suddiviso in maniera modulare per garantire flessibilità e leggibilità.

## Display OLED 0.96'

### Introduzione

Il display OLED viene utilizzato per visualizzare all'utente finale il risultato della trascrizione. Per poter interagire con il display viene utilizzata l'interfaccia I2C. L'I2C è un bus sincrono seriale master-slave a due fili pensato per collegare dispositivi a corto raggio.
Abbiamo quindi bisogno di solamente due linee di comunicazione:
- SDA(Serial Data Line): linea dedicata alla trasmissione dei dati.
- SCL(Serial Clock Line): linea dedicata alla sincronizzazione (clock).

L'I2C lavora secondo la logica master-slave: il microcontrollore funge da master, decide quando e con chi comunicare, mentre il display da slave.
Il funzionamento e l'interazione tra il display e altri moduli è permessa grazie all'utilizzo di un controller, l'SSD1306, il quale gestisce l'interfaccia di comunicazione I2C e la trasformazione dei dati in segnali elettrici per accendere i pixel del display.

### Funzionamento

#### Collegamenti Hardware

Per prima cosa occorre effettuare il collegamento fisico tra il display e il microcontrollore:
![Screenshot 2025-04-16 alle 11 40 52](https://github.com/user-attachments/assets/6484dc3a-1e19-47c2-b318-d67074a187b3)

Ecco i passaggi fondamentali che ho utilizzato per interfacciarmi con il display nel mio progetto:
1. Inizializzazione del bus I2C
2. Invio di comandi di setup: invio di byte speciali che dicono al controller come comportarsi. (es. accendi il display, imposta il cotrasto)
3. Scrittura dei dati.

Ma adesso andiamo un po più nello specifico.

#### Collegamenti Software

Successivamente occorre spostarsi su Arduino IDE e installare le librerie necessarie per comunicare con tale modulo. Nel particolare ci occorrono:
- ```Adafruit_GFX.h ```e```Adafruit_SSD1306.h```: per effettuare operazioni sul display.
- ```Wire.h```: per utilizare l'interfaccia I2C.

Per inizializzare il display occorre prima creare un oggetto Adafruit_SSD1306 e successivamente chiamare la funzione `begin(vcs, addr);` dove:
- vcs: si passa solitamente SSD1306_SWITCHCAPVCC che genera il voltaggio del display dalla sorgente 3.3V
- addr: l'indirizzo I2C del display. Ogni dispositivo collegato al bus ha un indirizzo unico a 7 bit. Questo permette al master (microcontrollore) di sapere a chi inviare i dati. Solitamente l'indirizzo corretto è 0x3C, ma si può sempre verificare con uno sketch di test.

La libreria `Adafruit_SSD1306.h` mette a disposizione funzioni per gestire la visualizzazione del testo sul display.
Il seguente snippet di codice mostra l'inizializzazione del display e una funzione per aggiornare il contenuto visualizzatile sul display.

```
Adafruit_SSD1306 display(SCREEN_WIDTH,SCREEN_HEIGHT, &Wire, OLED_RESET);

void updateDisplay(String message){
  // Aggiorna il display OLED con il testo ricevuto
      display.clearDisplay();
      display.setTextSize(2);
      display.setTextColor(SSD1306_WHITE);
      display.setCursor(0, 0);
      display.println(message);
      display.display();
}

void setupDisplay(){
  // Inizializza il display OLED
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) { 
    Serial.println("SSD1306 allocation failed");
    while(true) delay(100);
  }
  display.clearDisplay();
  display.display();
}

```


