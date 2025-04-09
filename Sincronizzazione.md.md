Durante la fase di testing della connessione del dispositivo con il broker mqtt, ho notato che la connessione falliva ripetutamente nel corso del tempo. Ho deciso quindi di loggare lo stato della connessione. La connessione non poteva essere stabilita a causa di un timeout (status = -2). Dopo qualche ricerca sono riuscito a capire che il problema era nella validazione dei certificati di AWS IoT Core.
Quando si istaura una connessione sicura TLS/SSL, il processo di handshake include la validazione di alcuni certificati. In questi ceritificati sono presenti diverse informazioni tra cui:
- la data di inizio validità del certificato
- la data di fine validità del certificato
Il dispositivo durante il processo di handshake controlla proprio queste date per capire se i certificati sono validi.
Come fa a controllarli?
Ogni dispositivo, compre il mio esp32, ha a disposizione un orologio interno che tiene traccia del tempo. In alcuni casi l'orologio interno può risultato impreciso, a volta addirittura non settato correttamente quando il dispositivo si avvia.
Se il l'orologio del dispositivo non è sincronizzato o settato correttamente, i certificati potrebbero apparire "scaduti" o "ancora non validi". In entrambi i casi il dispositivo rifiuterà di stabilire una connessione e l'handshake fallirà.
Per aggiornare l'orologio interno del dispositivo si utilizza un server di tempo affidabile, chiamato server NTP (Network Time Protocol).
Ho utilizzato la libreria ‘‘<time.h>‘‘