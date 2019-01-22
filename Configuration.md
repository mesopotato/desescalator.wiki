PHP wird nicht mehr verwendet.


# Configuration Files

Es werden zwei Konfigurations-Dateien benötigt.

Die erste Datei ist unter __/src/config.php__ zu finden. In dieser Datei befinden sich alle nicht sensitiven Daten der Applikation.

Die zweite Datei ist ausserhalb des Stammverzeichnis zu finden, da es einige Daten enthält die nicht öffentlich sein dürfen. Die Datei befindet sich im Verzeichnis __../desescalator_cofig/secret.php__. Das Verzeichnis sollte sich im selben Verzeichnis befinden wie das Stammverzeichnis.

# Configuration.php

Die Configuration-Klasse stellt Tokens und Access-Keys für die Twitter API zur verügung.

## Usage
Es gibt jeweils eine Methode für jeden der vier Tokens:  
```php
 $conf = new Configuration();
 $cont->getAPI_KEY();
 $cont->getAPI_SECRET_KEY();
 $cont->getACCESS_TOKEN();
 $cont->getACCESS_TOKEN_SECRET();
```