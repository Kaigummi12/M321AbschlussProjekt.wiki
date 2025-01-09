# M321 Abschlussprojekt
**Gruppe:** Kai Wenninger, Livio Graf
## Projektdefinition
Projektdefinition Das Ziel des Projekts ist es, einen bestehenden Monolithen in mehrere Microservices umzuwandeln. Als Grundlage dient ein Online-Shop. Die einzelnen Funktionen, wie z. B. Warenkorb, Kundenverwaltung oder Bestellprozess, sollen als eigenständige Services umgesetzt werden. Dadurch werden die Komponenten unabhängig, skalierbar und besser wartbar.

## Architektur
(DER USER SERVICE FEHLT AUF DER SKIZZE)
### Skizze
![image](https://github.com/user-attachments/assets/f2223fdc-afcd-415f-aee8-3aa2861ebc15)

### Überlegungen
Unsere Architektur ist folgendermassen aufgebaut. Der Einstiegspunkt ist das Gateway dieses leitet die Anfrage weiter über den Service Discovery zu den Services. Durch den Service Discovery kann sichergestellt werden das die Anfrage an den richtigen Service gesendet wird. Der Service Discovery dient als zentraler Ort an dem sich jeder Services der Microservice Architektur registrieren muss.
In unserer Architektur ist auch Kafka eingebaut damit Nachrichten zwischen den unterschiedlichen Microservices vermittelt werden können. _Wie genau wir Kafka in unserer Architektur verwenden legen wir noch fest_.

### Services
Für drei Services haben wir uns entschieden welche wir umsetzten werden. Jeder der Services hat seine eigene Datenbank:
* **Produkt-Service:** Bietet eine Schnittstelle mit CRUD Funktionalitäten für Produkte.
* **Bestellung-Service:** Bietet eine Schnittstelle mit CRUD Funktionalitäten für Bestellungen.
* **Warenkorb-Service:** Bietet eine Schnittstelle mit CRUD Funktionalitäten für Warenkörbe.

