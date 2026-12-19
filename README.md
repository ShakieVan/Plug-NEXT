# Plug NEXT

Eine Android-App, die Funksteckdosen schaltet – **ohne Hersteller-App, ohne
Cloud und ohne Heim-WLAN**. Die Dose bekommt einen eigenen Funkschlüssel und
wird per Bluetooth für eine gewählte Zeit eingeschaltet; am Ende klingelt auf
Wunsch das Handy.

<p>
  <img src="media/geraeteliste.png" width="24%" alt="Geräteliste: Karte mit Ablaufbalken, Schnellwahl und Powertaste">
  <img src="media/zeit-abgelaufen.png" width="24%" alt="Karte, deren Zeit abgelaufen ist">
  <img src="media/alarm.png" width="24%" alt="Alarmseite, wenn die Zeit um ist">
  <img src="media/teilen.png" width="24%" alt="Teilen mit Familienmitgliedern oder dem eigenen Zweithandy">
</p>

> Plug NEXT ist ein privates Projekt und steht in keiner Verbindung zu Shelly
> oder einem anderen Hersteller. Die App stellt beim Einrichten die Dose um
> (eigenes Skript, Kennwörter, Cloud aus). Benutzung auf eigene Verantwortung.

## Unterstützte Geräte

- **Shelly Plug M Gen3** (S3PL-30110EU), geprüft mit Firmware 2.1.99.

Die App ist so aufgebaut, dass weitere Gerätetypen dazukommen können.

## Herunterladen

Die aktuelle Fassung steht unter
**[Releases](https://github.com/ShakieVan/Plug-NEXT/releases/latest)** als
Datei `Plug-NEXT-X.Y.Z.apk`.

1. Die APK auf dem Handy herunterladen und öffnen.
2. Android fragt beim ersten Mal, ob der Browser oder die Dateien-App
   „unbekannte Apps“ installieren darf – einmal erlauben.
3. Beim ersten Start die Bluetooth-Berechtigung („Geräte in der Nähe“)
   erlauben.
4. Wer den Alarm nutzt: Zeigt die Geräteseite „Die Vollbild-Anzeige ist nicht
   erlaubt“, auf „Erlauben“ tippen. Android schaltet sie bei der Installation
   aus einer Datei ab; ohne sie klingelt es nur, und der Bildschirm bleibt aus.

Voraussetzung: Android 13 oder neuer und Bluetooth. Google-Dienste braucht die
App nicht. Die Oberfläche ist deutsch.

Eine neue Fassung wird genauso heruntergeladen und über die alte installiert;
Geräte und Einstellungen bleiben erhalten. Die App selbst geht nie ins
Internet und sucht deshalb auch nicht nach Updates.

## So funktioniert es

- **Einrichten:** Die Dose einstecken und in der App „Gerät hinzufügen“
  wählen. In den ersten 15 Minuten nach dem Einstecken richtet die App sie
  per Bluetooth ein: eigener Funkschlüssel, Admin-Kennwort, Cloud und Matter
  aus, Taste an der Dose auf Wunsch gesperrt, das WLAN der Dose aus oder mit
  Kennwort. In ein Heimnetz kommt die Dose dabei nie.
- **Schalten:** Das Handy sendet ein verschlüsseltes Bluetooth-Signal mit der
  gewünschten Laufzeit, die Dose schaltet und meldet ihren Zustand zurück.
  Mitgeschnittene Signale sind wertlos, weil jedes nur einmal gilt. Die Dose
  schaltet nach Ablauf selbst ab – auch wenn das Handy dann nicht in der Nähe
  ist.

## Was sie kann

- **Schalten mit Laufzeit:** ein Tipp auf die Karte oder die Powertaste für
  die Standard-Dauer, Schnellwahl für bis zu drei eigene Zeiten, sonst Räder
  für Stunden und Minuten in 5-Minuten-Schritten.
- **Ablaufbalken:** Der Hintergrund der Karte läuft mit der Restzeit ab –
  ebenso jede Zeile im Widget.
- **Alarm, wenn die Zeit um ist:** je Gerät einschaltbar, mit eigenem Ton,
  Vibration und Schlummern, auch über dem Sperrbildschirm. Praktisch für die
  Waschmaschine: einschalten heißt zugleich Wecker stellen.
- **Teilen per QR-Code:** Familienmitglieder bekommen einen eigenen Schlüssel,
  der nur schalten darf und sich einzeln wieder entziehen lässt (bis zu acht
  je Dose). Das eigene Zweithandy bekommt eine Kopie. Mehrere Geräte passen in
  einen Code.
- **Widget:** durchsichtige Geräteliste für den Startbildschirm, ein Tipp
  schaltet, ein Balken zeigt die Restzeit.
- **Reihenfolge** der Geräte per Ziehen, in App und Widget.
- **Rückfrage vor dem Ausschalten**, solange Zeit läuft (je Gerät
  einschaltbar).
- Die Dose stellt über das Funksignal ihre Uhr; die Leistung in Watt wird
  beim Schalten mit angezeigt.

## Daten und Berechtigungen

Plug NEXT sammelt nichts und sendet nichts über dich oder dein Handy. Die App
hat **keine Internet-Berechtigung**. Funkschlüssel und Kennwörter liegen
verschlüsselt auf dem Handy und sind von Android-Sicherungen ausgenommen.

| Berechtigung | Wofür |
| --- | --- |
| Geräte in der Nähe (Bluetooth) | Dosen finden, einrichten und schalten |
| Kamera | nur zum Scannen eines Teilen-Codes; das Bild wird nicht gespeichert |
| Benachrichtigungen, Vollbild-Meldungen | Alarm, auch über dem Sperrbildschirm |
| Exakte Alarme | Alarm auf die Sekunde, wenn die Zeit um ist |
| Nach dem Neustart ausführen | einen gestellten Alarm nach einem Neustart wieder planen |
| Vibration, Vordergrunddienst | Klingeln |

## Gut zu wissen

- Wer an die Dose herankommt, kann sie mit ihrer Taste auf Werkseinstellungen
  zurücksetzen (in der ersten Minute nach dem Einstecken zehn Sekunden
  drücken). Soll das niemand können, muss die Taste abgedeckt sein.
- Das Admin-Kennwort der Dose sollte lang sein: Die Dose sperrt nach falschen
  Versuchen nicht.
- Geht das einzige Handy mit dem Hauptschlüssel verloren, hilft nur
  Zurücksetzen und neu Einrichten. Eine Kopie auf einem zweiten Handy ist die
  Sicherung.
- Ein Handy erfährt nicht von selbst, wenn ein anderes schaltet. Die App fragt
  die Dosen beim Öffnen ab und zeigt sonst, von wann ihr Stand ist.
- Android zeigt bei Apps von außerhalb des Play Stores manchmal eine Warnung
  von Play Protect. Die APKs hier sind immer mit demselben Schlüssel signiert
  (SHA-256 des Zertifikats:
  `fda9cd94db98b2acd7170fe2c96761ea8a836953a12d1822c211862cdd2bd996`).
- Der Quellcode ist nicht öffentlich. Dieses Repository enthält die
  Beschreibung und die fertigen APKs.
- Die App nutzt Bibliotheken von AndroidX, Kotlin, ZXing und Reorderable:
  [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
