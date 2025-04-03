# Introduzione

## Contesto e motivazione
Le migliori idee nascono spesso dalle esperienze personali e dalla necessità di superare le avversità quotidiano.
Ho vissuto in prima persona il problema della comunicazione con persone non udenti. Mio nonno, a causa di una malattia rara, ha perso completamente l'udito e la possibilità di riacquisirlo attraverso interventi chirurgici e con tecnologia avanzate presenti sul mercato.
Questa esperienza mi ha motivato nel trovare una soluzione che potesse rendere la comunicazione più accessibile.

EcoEye nasce con l'ambizione di creare uno strumento tecnologico che trasformi il parlato in testo visualizzatile su un paio di occhiali "intelligenti", rendendo facile la comunicazione tra la persona non udente e il mondo che lo circonda.

Questo prototipo vuole essere la base per lo sviluppo di un prodotto industriale che può essere effettivamente utile alla società.

## Panoramica del progetto
Ecoeye integra:
-  **un'app Android**: sviluppata in Jetpack Compose e Kotlin. Viene sfruttato il microfono del dispositivo per registrare l'audio e inviare tale informazione al modulo ESP32.
- **Un modulo ESP32-WROOM-32**: che grazie al Bluetooth Low Energy (BLE) riceve i dati audio dal dispositivo Android. Sfruttando la connessione Wi-Fi, inoltra questi dati ad AWS IoT Core.
- **AWS IoT Core e Amazon Transcribe**: il cloud elabora i dati, trascrivendoli in testo e li restituisce al modulo ESP32.
- **Display 0,96' OLED**: La trascrizione viene infine visualizzata su un display.
![Schema_Funzionamento_EcoEye drawio](https://github.com/user-attachments/assets/34d50a19-cb4a-4e24-aec9-d5402cb89560)


