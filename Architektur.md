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

## Entities
Wir haben folgende Entitäten erstellt.

### Order

![image](https://github.com/user-attachments/assets/e82fef45-88ca-4f47-a3db-6f038b9d886c)

Die Datenbank des Order-Services besteht aus zwei Tabellen: Order und ordered_products.
Eine Bestellung (Order) kann mehrere Produkte (ordered_products) enthalten.

### User

![image](https://github.com/user-attachments/assets/b4f0c2fa-714d-4090-9151-00bc7d544868)

Die Datenbank des User-Services enthält eine Tabelle namens User.
Die Tabelle speichert Informationen wie user_id, username und password.

### Product

![image](https://github.com/user-attachments/assets/54c1c7cd-e572-46eb-a7cc-941f02e60e31)

Die Datenbank des Product-Services enthält eine Tabelle namens Product.
Diese Tabelle speichert Informationen wie product_id, product_name und prize.

### Cart

![image](https://github.com/user-attachments/assets/9cb7de5f-37f4-427b-9c12-431f4ba6111c)


Das Diagramm zeigt die Beziehung zwischen den Tabellen cart und cart_product. 
Jede Zeile in cart kann mehrere Zeilen in cart_product haben.


