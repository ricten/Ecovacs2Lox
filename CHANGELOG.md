# Changelog

Alle Änderungen an diesem Plugin. Schema: MAJOR.MINOR.PATCH.

## [0.1.3] - 2026-12-10

### Behoben
- **DEEBOT X12S (und verwandte Modelle): „Das Protokoll des Roboters wurde nicht erkannt“.** Diese Roboter sprechen JSON, lehnen aber `getCleanInfo` und `getCleanInfo_V2` mit Code 20003 („rcp not support“) ab, sodass die Erkennung scheiterte. Die Erkennung probiert jetzt als letzte Möglichkeit `getWorkState` (Reihenfolge: `getCleanInfo_V2`, `getCleanInfo`, `getWorkState`). Antwortet der Roboter darauf, liest das Plugin den Reinigungszustand daraus (`robotState.state`, `paused`): `idle`, `goCharging` (Rückfahrt), Pause und `clean` (Reinigung, Art unbekannt: Status „Reinigt (Reinigung)“). Ein anderer Zustandsname erscheint unverändert im Wert `modus`. Das Protokoll wird mit dem Kennzeichen `ws` in `protokoll.json` gemerkt; auch die Push-Meldung `onWorkState` wird gelesen. Die Antwortformen stammen aus der Rückmeldung eines Testers (Firmware 1.77.2), **am Roboter nicht von mir geprüft**.
- Für diese Roboter sind `start`, `stopp`, `pause` und `weiter` vorerst gesperrt („bei diesem Modell nicht möglich“): Die Befehlsnamen sind nicht bekannt, und das Plugin rät nicht. `laden`, `saugstufe`, `wasserstufe` und `finden` laufen wie bei den anderen JSON-Modellen (ungeprüft).

## [0.1.2] - 2026-12-07

### Behoben
- **Anmeldung nach der Umstellung bei Ecovacs (seit etwa 26.11.2026):** Die bisherige Anmeldung endete bei neuen Installationen in „Verifizierung nötig“, und die Code-Anforderung beantwortete Ecovacs mit `0003 Parameter error`, sodass nie eine E-Mail ankam (betrifft alle Nutzer, auch Home Assistant). Das Plugin meldet sich jetzt wie die aktuelle Ecovacs-App an: `user/login2` (Version 2 der Schnittstelle) mit Konto und Passwort, beide mit dem öffentlichen Schlüssel der Ecovacs-Cloud verschlüsselt. Verlangt Ecovacs eine Bestätigung („HIGH_RISK“), fordert „Code per E-Mail anfordern“ den Code mit dem neuen Verfahren an (`EMAIL_LOGIN_RISK_CHECK`), „Code bestätigen“ schließt die Anmeldung über `user/loginByRiskVerify` ab. Antwortet Ecovacs noch nach dem alten Verfahren (1013), gilt der bisherige Weg. Vorlage für den Ablauf: Pull Request #1920 von deebot-client (nur das Protokoll, kein Code übernommen). Am echten Konto noch nicht geprüft.
- **Keine Anmeldeversuche mehr, solange die Bestätigung aussteht:** Der Dienst meldete sich in diesem Zustand alle 2 Minuten neu an; Ecovacs sperrte die Anmeldung dann zeitweise („Limit erreicht, später erneut versuchen“). Jetzt wartet er nur noch auf den Code aus der Weboberfläche (oder einen Neustart bzw. geänderte Zugangsdaten).
- **Zeitüberschreitungen beim Anmeldeserver:** Kommt eine Verbindung gar nicht zustande (Anmeldeserver liefen zeitweise bei jeder zweiten Verbindung in eine Zeitüberschreitung), wiederholt das Plugin die Anfrage bis zu zweimal. Anfragen, die den Server erreicht haben, werden nicht wiederholt.

### Geändert
- Das Passwort geht nicht mehr als MD5-Hash, sondern verschlüsselt mit dem öffentlichen Schlüssel der Ecovacs-Cloud an Ecovacs (wie in der App). Gespeichert bleibt es wie bisher nur in der Konfigurationsdatei des Plugins (0600).
- **Bestehende Installationen:** Die nächste Anmeldung (spätestens bei der Erneuerung des Tokens, etwa wöchentlich) läuft über das neue Verfahren. Kann sein, dass Ecovacs dabei einmal einen Code per E-Mail verlangt; dann zeigt der Reiter „Konto“ „Verifizierung nötig“.

## [0.1.1] - 2026-11-13

### Behoben
- Speichern im Reiter „Geräte“ mit leerem Feld „Name im Topic“ setzte den Namen fest auf `roboter`, statt den Namen aus der Ecovacs-App zu behalten. Dadurch wechselten die Topics (`ecovacs/roboter/…` statt `ecovacs/<Name aus der App>/…`) und bereits angelegte Gateway-Abos und Miniserver-Eingänge blieben ohne Werte. Ein leeres Feld bleibt jetzt leer, es gilt der Name aus der App. **Wer den Namen schon auf `roboter` gespeichert hat:** im Reiter „Geräte“ das Feld leeren (oder den gewünschten Namen eintragen) und speichern.

## [0.1.0] - 2026-11-13

Erste Version (Beta). Ersetzt den ioBroker-Adapter ecovacs-deebot.

### Neu
- Anmeldung bei der Ecovacs-Cloud (E-Mail, Passwort, Land) mit **Geräteverifizierung per E-Mail-Code**, die das Plugin in der Weboberfläche abwickelt; der Zugriffstoken wird gespeichert, rechtzeitig erneuert und übersteht Neustarts und Updates.
- Alle Roboter des Kontos (bis zu fünf), je Roboter Name im Topic, Protokoll und Befehlsfreigabe.
- **Ältere Modelle (Protokoll XML**, z. B. Deebot 500/600/700/900): Status, Akku, Reinigungsart, Ladezustand, Saug- und Wasserstufe, Wassertank, Ruhezustand, Summen, Verschleißteile, Fehler. **Am Deebot 605 geprüft** (Anmeldung, Abfragen, Push-Meldungen und die Steuerbefehle finden, start, pause, weiter, stopp, laden, saugstufe; `wasserstufe` nicht, der Roboter hatte keinen Wassertank eingesetzt). Der 605 fährt nach `pause` nach wenigen Sekunden von selbst zur Station: `weiter` wirkt nur, wenn es sofort nach der Pause kommt.
- **Neuere Modelle (Protokoll JSON**, OZMO 920/950, T-, N- und X-Reihen, mit und ohne V2-Befehle): nach der Protokollbeschreibung gebaut, **ungeprüft** (kein Testgerät). Das Protokoll wird automatisch erkannt und gemerkt.
- Push-Meldungen der Roboter über den MQTT-Server der Cloud, dazu Abfragen per HTTPS (alle 20 s während der Reinigung, sonst alle 2 Minuten, alle Werte alle 5 Minuten einstellbar).
- Befehle aus Loxone (ab Werk gesperrt, mit Quittung): start (auto, kante, spot), stopp, pause, weiter, laden, saugstufe, wasserstufe, finden; in den drei Stufen „steuern“, „einstellen“, „finden“ je Roboter freizugeben. Die Steuerbefehle sind am Deebot 605 geprüft (siehe oben), an neueren Modellen nicht.
- Lebenszeichen `ecovacs/status/ok|zaehler|ts`, Healthcheck, Gateway-Abo-Prüfung, Weboberfläche im LoxBerry Design System (ohne JavaScript), PHP 7.4 bis 8.4.
- Abfragen, die ein Roboter nicht kennt (laufen in einen Timeout von 20 s), werden nach zwei Fehlschlägen nicht mehr gestellt.

### Hinweise
- Inoffizielle Schnittstelle der Ecovacs-App: Ecovacs kann sie ändern oder sperren.
- Der MQTT-Server der Cloud nutzt ein Zertifikat einer eigenen Ecovacs-Zertifizierungsstelle; es wird nicht geprüft (Anmeldung und Befehle gehen per HTTPS mit geprüftem Zertifikat).
- Nicht enthalten: Karten, Räume und Zonen, Zeitpläne, Luftreiniger, Modelle mit XMPP (eco-legacy).
