# Wi-Fi su ESP-32
In questa sezione tratteremo l'utilizzo del Wi-Fi sfruttando il nostro microcontrollore. Approfondiremo le sue configurazioni, la ricerca delle reti disponibili, come creare una connessione stabile e tutto ciò che riguarda l'indirizzo IP del nostro dispositivo.

## Configurazioni 
Prima di iniziare la trattazione di questa tematica, ricordiamo alcuni termini utili al fine di comprendere la spiegazione.
Un Access Point rappresente un dispositivo esistente nella rete che offre connessione. Un dispositivo può connettersi ad esso per iniziare a trasmettere/ricevere dati sulla rete.
Una Stazione invece è un termine utilizzato per indicare tutti quei dispositivi che si connettono alla rete
### Wi-Fi Station Mode
E' la modalità in cui un dispositivo si comporta come un cliente della rete Wi-Fi. L'ESP32 si connette ad un Access Point esistente!
 
![image](https://github.com/user-attachments/assets/a68fcdc1-8b07-41f5-879b-95de2f0619c5)

Nello specifico ecco cosa avviene:
- l'ESP32 effettua una scansione dei canali Wi-Fi disponibili
- Seleziona una rete tra quelli visibili (SSID)
- Avvia una procedura che permette l'autenticazione e l'associazione
- Una volta associato riceve un indirizzo IP dal router e può iniziare a trasmettere o ricevere i dati dalla rete
Questa rappresenta la modalità Wi-Fi di default all'interno dell'ESP32. 
Il microcontrollore si connette alla rete proprio come un computer si connette con un router. Se il router è connesso ad internet, allora il nostro ESP32 è pronto a scambiare informazioni.
Un microcontrollore in questa configurazione può fungere sia da client, inviando richieste ad altri dispositivi nella rete, oppure da server. In questo secondo caso, altri dispositivi nella rete invieranno delle richieste all' ESP32.

Il dispositivo esp-32 nel progetto svolgerà proprio il ruolo di stazione. Infatti si connetterà ad una rete esistente e inzierà il processo di trasmissione dei dati relativi al parlato registrato sulla rete per poi attendere una risposta.

Per stabilire una connessione con un AP disponibile nelle vicinanze, per prima cosa occorre definire due variabili che contenga `const char* ssid = "ilNomeDellaTuaRete";`, `const char* password = "laTuaPassword";`.
Il passo successivo è quello di stabilire una connessione e verificare il suo stato attuale. Utilizziamo la funzione `WiFi.begin(ssid, password);`.
Tale funzione permette di settare la connessione e restituisce lo stato della connessione. `WL_CONNECTED` indica che la connessione è stata stabilita, mentre `WL_IDLE_STATUS` in caso contrario.

Stampare lo stato della connessione sul Monitor seriale può aiutare a comprendere se l'associazione tra l'ESP32 e il router è avvenuta con successo. Ci sono molte funzioni che ci vengono in aiuto in questo caso.
Controllare continuamente lo stato della connessione può risultare svantaggioso, per questo l'aggiunta di un delay di qualche secondo tra un tentativo e il successivo è ottimale.

Riporto qui la classe completa:
<pre> ```cpp 
void setupWiFI(){
  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password); 

  while(WiFi.status() != WL_CONNECTED){
    Serial.print(".");
    delay(100); 
  }
  Serial.print("\nConnesso alla rete Wi-Fi");
  Serial.print("Local ESP32 IP: ");
  Serial.print(WiFi.localIP());
}
 ``` </pre>

Analizzeremo per completezza anche le altre due modalità.

### Access-Point Wi-Fi
L'esp-32 creare una propria rete Wi-Fi alla quale i dispositivi possono collegarsi.
![image](https://github.com/user-attachments/assets/90c69a96-06a1-4e6c-8396-35e7b013a993)
- l'esp32 crea la rete e fornisce ad essa un nome identificativo (SSID)
- Inizia a trasmettere u "beacon" per avvertire i dispositivi vicini della sua presenza
### Wi-Fi Station Mode + AP
L'esp-32 può comportarti anche simultaneamente come Access Point e Station.
