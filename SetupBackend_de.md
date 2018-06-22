# Backend Setup

Für das Setup, des backends werden weitere Libaries benötigt. Gebe hierfür die folgenden zwei Befehle in ein Konsolenfenster ein.
```
go get github.com/go-sql-driver/mysql

go get golang.org/x/crypto/bcrypt
```
Als nächstes muss die login.json datei konfiguriert werden. Mitgeliefert wird eine Datei namens login.json.default. Entferne bei dieser, dass .default und ändere die entsprechenden Werte, so dass diese zu deiner MYSQL Datenbank passen.

Nun logge dich in einem Konsolenfenster in deine MYSQL datenbank ein und erstelle eine neue Datenbank namens OS3.
```
CREATE DATABASE os3 CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Bevor du das Backend ausführen kannst benötigst du noch Zertifikate für die TLS Verschlüsselung. Diese erhält man von einem CA oder erstellt sie mit z.B. mit open ssl wie folgt:
```
openssl req -x509 -nodes -newkey rsa:2048 -keyout server.rsa.key -out server.rsa.crt -days 3650
```


Nun musst du main.go nur noch bauen und ausführen. Tippe dafür folgendes in eine Konsole im /PathToProject/backend Ordner.
```
go build main.go
```

**Wenn du windows nutzt kannst du auch die build.bat ausführen. Diese erstellt alles außer der Datenbank und den logindaten.**

## [Hier](https://github.com/Jugendhackt/OS3/wiki/CommunicationWithBackend_de) geht es zur Kommunikation mit dem Backend