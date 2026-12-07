# Homescreen Hub

Der Hub verbindet die Homescreen-Wandpanels mit Home Assistant. Er verwaltet Panels, Dashboards,
Hinweise, Fotos und Firmware-Updates.

## Web-App

Die Web-App steht in der Seitenleiste unter „Homescreen“ (nur für Admins), auch über Nabu Casa.
Im LAN ist sie außerdem unter `http://homescreen.local:8420/` oder `http://<Adresse von Home
Assistant>:8420/` erreichbar.

## Panels

Die Panels finden den Hub per mDNS (`homescreen`) und sprechen ihn im LAN auf Port 8420 an. Ein
neues Panel zeigt einen Kopplungscode; bestätigt wird er in der Web-App. Den Zugang der Panels zu
Home Assistant (Adresse und Token) trägt man in der Web-App ein.

## Optionen

Alle Optionen außer Log-Stufe und Fotoordner sind optional. Was hier gesetzt ist, lässt sich in
der Web-App nicht mehr ändern; HA-Zugang und Brücken-Token pflegt man darum am besten dort. Fotos
kommen in den Ordner `homescreen` im Medienordner von Home Assistant.

## Backup

Home Assistant stoppt den Hub für das Backup der App kurz. Der Bild-Cache ist nicht im Backup.

Mehr: `docs/betrieb/hub-als-ha-app.md` im Homescreen-Repo.
