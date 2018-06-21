# Backend Setup

Für das Setup, des backends werden weitere Libaries benötigt. Gebe hierfür die folgenden zwei Befehle in ein Konsolenfenster ein.
```
go get github.com/go-sql-driver/mysql

go get golang.org/x/crypto/bcrypt
```
Als nächstes muss die login.json datei konfiguriert werden. Mitgeliefert wird eine Datei namens login.json.default. Entferne bei dieser, dass .default und ändere die entsprechenden Werte, so dass diese zu deiner MYSQL Datenbank passen.

