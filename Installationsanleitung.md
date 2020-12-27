In der hier beschriebenen Anleitung wird XAMPP verwendet, um die Webapp auf einem Endgerät für Testzwecke zum Laufen zu kriegen.
Die Konfigurationsschritte für einen Webserver oder ein Endgerät mit einem alternativen Softwarepaket können jedoch alternativ umgesetzt werden. 
Vorausgesetzt sind jedoch folgende Dinge: Eine MariaDB-Datenbank (Syntax sollte mit MySQL kompatibel sein, dies wurde jedoch nichts getestet) und ein Webserver mit PHP 7.4.

Die Anleitung richtet sich an fortgeschrittene Benutzer. Die XAMPP-Installation ist nicht teil dieser Anleitung.

## Schritt 1: Der Code
Als erstes gilts alle Dateien des Repositorys herunterzuladen. Dazu [hier](https://github.com/hdptrck/webshop/archive/main.zip) klicken. Das ZIP anschliessend am gewünschten Ort entpacken. Für uns sind die Order "install" und "webroot" sowie die Datei "pw.inc.php" relevant. Wo die Dateien/Ordner auf dem Betriebssystem abgelegt werden, spielt keine Rolle. Wichtig ist jedoch, dass die Beziehung zwischen "pw.inc.php" und "webroot" bestehen bleibt.

## Schritt 2: Webserver Konfiguration
Nun muss der Webserver so konfiguriert werden, dass es die Dateien auch anzeigt.
Bei Apache funktioniert dies wie folgt:
In der httpd.conf (Bei XAMPP für Windows ist diese unter C:\xampp\apache\conf\httpd.conf zu finden) den DocumentRoot anpassen: 
`DocumentRoot "C:/Pfad/zu/den/Dateien/webshop/webroot"`