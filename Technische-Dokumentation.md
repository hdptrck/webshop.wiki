## Erklärung vorab
Diese Technische Dokumentation berücksichtigt nur die Funktionen der Applikation wie sie von der Seite der Schule gefordert wurden. Dementsprechend ist die Dokumentation nicht vollständig.
Die einzelnen Doku-Punkte wurden Anhand des vorgegebenen Kompetenzrasters strukturiert. Eine Überschrift beschreibt jeweils einen Punkt im Kompetenzraster.
Die Überschriften bestehen aus einer Zahl und einem Buchstaben. Die Zahl gib den Kompetenzbereich (Zeile) und der Buchstabe den Teil (Spalte) an.

## Kompetenzpunkte
### 1B
Wird hier nachfolgend beschrieben.
### 1C
Es wurde darauf geachtet, die "Kommunikation" zwischen den einzelnen Seiten zu ermöglichen.
Dies wurde beispielsweise an folgenden Fällen ermöglicht: Der Benutzer möchte sein Passwort zurücksetzen und fordert unter `forgotPassword.php` einen Link an. Er lässt diesen jedoch auslaufen. Dennoch drückt er dann auf den Link und öffnet somit `resetPassword.php` dieses File merkt, dass der Link abgelaufen ist und sendet den Benutzer an `forgotPassword.php` zurück, welche dann eine passende Meldung anzeigt.
Ähnliche Meldungen passieren an folgenden Orten:
`register.php` -> `login.php` (Registrierung erfolgreich)

`resetPassword.php` -> `[login.php](https://github.com/hdptrck/webshop/blob/main/webroot/login.php)` (Zurücksetzten des Passworts erfolgreich)
`logout.php` -> `login.php` (Ausloggen erfolgreich)
`shoppingCart.php` -> `shop.php` (Bestellung abgeschickt)

Wo sinnvoll werden dem Benutzer auf der Seite Informationen ausgegeben. Dies ist beispielsweise bei `privileges.php` (Wenn die Berechtigungen eines Benutzers geändert wurden) oder bei `detail.php` (wenn ein Produkt zum Warenkorb hinzugefügt wurde) der Fall.
### 2B
Umfangreiche Benutzereingaben finden beispielsweise auf folgenden Seiten statt: `register.php`, `login.php`, `addProduct.php` oder `shoppingCart.php`.
An all diesen Orten wird die Eingabe sowohl clientseitig als auch serverseitig validiert.
Die clientseitige Validierung erfolgt dabei meistens mit simplen HTML-Attributen wie required oder type. Im `shoppingCart.php` funktioniert die clientseitige Validierung neben dem HTML-Attributen nicht mehr nur hundertprozentig clientseitig sondern in einem Zusammenspiel mit dem Backend. So werden Daten asynchron an das Backend (`shoppingCartHandler.php`) gesendet und serverseitig validiert, ohne dass der Benutzer die Seite neu laden muss.
Die serverseitige Validierung funktioniert ebenfalls meistens simpel mit der Überprüfung, ob es eine Zahl, eine E-Mail etc. ist. Zusätzlich kommt hier aber noch der Datenbank-Abgleich hinzu, also existiert diese Eintrag überhaupt resp. schon?
### 2C
Fast alle Seiten greifen auf die Datei `sessionChecker.php` zu. Diese überprüft, ob die Session gültig ist. Wenn nicht, sendet er den Benutzer zur Login Seite. Falls sich der Benutzer dann gültig einloggt (oder ein RememberMe aktiv ist) wird er auf die angeforderte Seite zurückgesendet. Dies ist dadurch möglich, da der `sessionChecker.php` die ursprünglich angeforderte URL mitliefert.
Für nicht-autorisierte Benutzer steht nur `login.php`, `register.php`, `resetPassword.php`, `forgotPassword.php`, `logout.php` und `index.php` zur Verfügung.
### 3B
Das Password wird nur als Hash in der Datenbank gespeichert (`register.php` oder `resetPassword.php`). Ausserdem kommen Hashes für das RememberMe zum Einsatz.
Der Benutzer DB-User webShopBackend (`db.inc.php`) besitzt nur die minimal nötigen Berechtigungen INSERT, SELECT, UPDATE, DELETE in der Datenbank webshop (`db_setup.sql`).
### 3C
Bei allen Benutzereingaben kommt grundsätzlich die PHP-Funktion htmlspecialchars() zum Einsatz. Ausserdem wird die Datenbank nur mit prepared Statements aufgerufen (Dies stimmt teilweise nicht, wenn dem Statement keine variablen Angaben mitgeliefert werden). 
### 4B
Die Registrierung erfolgt im `register.php`. Erfasst wird dabei der Vor- und Nachname, die E-Mail (welche gleichzeitig der Benutzername ist) sowie ein selbstgewähltes Passwort.
Der Login erfolgt anschliessend im `login.php`.
### 4C
Das Erfassen, Ändern und Löschen zusätzlicher Daten wird mit der Seite addProduct.php und detail.php komplett abgedeckt. In addProduct.php können Produkte hinzugefügt und geändert werden, in detail.php ist es möglich ein Produkt zu löschen. Zu erwähnen ist, dass auch an anderen Stellen genannte Aktionen mit anderen Elementen möglich sind. Die Produkte werden nicht effektiv in der Datenbank gelöscht, da sie potentiell noch in erstellten Bestellungen vorhanden sind und somit immer noch eine Existenzberechtigung haben. Sie werden lediglich durch einen "Soft-Delete" deaktiviert.
### 5A
Jeglicher HTML-Code wurde mit dem [Validator von W3C](https://validator.w3.org/) validiert. Für fast das gesamte CSS kam Bootstrap zum Einsatz. Der restliche CSS-Code wurde mit dem [Unicorn-Validator von W3C validiert](https://validator.w3.org/unicorn/).
### 5B
Für das gesamte Projekt wurde GitHub Project in diesem Repo verwendet.
### 5C
Der Code wurde, wo notwendig kommentiert. Die Skripte wurden in geeigneten Verzeichnissen abgespeichert und gruppiert. Innerhalb einer Datei wurde darauf geachtet, dass die angewandten Programmiersprachen immer an derselben Stelle aufzufinden sind (Reihenfolge: PHP, HTML, Javascript). Für die Formatierung des Codes wurde für HTML der vorinstallierte Formatter in Visual Studio Code verwendet, für PHP die Erweiterung PHP Intelephense verwendet.