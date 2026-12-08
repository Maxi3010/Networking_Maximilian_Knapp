# Python HTTP Client und Server

[English](README.md) · **Deutsch**

Ein Lernprojekt zum Thema Netzwerke. Es zeigt, wie TCP, HTTP/1.1, TLS und das Auslesen von Links aus HTML funktionieren, und zwar nur mit der Python-Standardbibliothek.

Das Repository enthält einen kleinen statischen Webserver und einen interaktiven HTTP-Client für die Kommandozeile. Der Client zeigt Statusinformationen und Header der Antwort an, liest die Links aus HTML-Seiten aus und lässt einen zwischen ihnen navigieren.

## Funktionen

- HTTP- und HTTPS-Verbindungen über TCP-Sockets
- Prüfung von TLS-Zertifikaten mit dem Standard-SSL-Kontext von Python
- Antworten werden vollständig gelesen, ohne feste Annahmen zur Größe des Bodys
- Unterstützung für `Transfer-Encoding: chunked`
- Parsen von Statuszeile, Headern und Body
- Linktext und Linkziel aus HTML auslesen
- Navigation über relative und absolute Links
- Lokaler statischer HTTP-Server, der mehrere Anfragen gleichzeitig bedient
- Schutz gegen Directory-Traversal-Angriffe
- Unit- und Integrationstests
- Keine Abhängigkeiten von Drittanbietern

## Projektstruktur

```text
.
|-- Maximilian.py          # Interaktiver HTTP-Client für die Kommandozeile
|-- connection_helper.py   # Wiederverwendbare Hilfe für TCP- und TLS-Verbindungen
|-- webserver.py           # Lokaler statischer HTTP-Server
|-- example.html           # Beispielseite mit Navigationslinks
|-- link1.html
|-- link2.html
|-- tests/
|   `-- test_networking.py
|-- LICENSE
|-- README.md              # Doku (Englisch)
`-- README.de.md           # Doku (Deutsch)
```

## Voraussetzungen

- Python 3.10 oder neuer
- Ein freier lokaler TCP-Port, standardmäßig `8080`

Das Projekt nutzt nur Module aus der Python-Standardbibliothek. Es muss nichts installiert werden.

## Loslegen

Repository klonen und in den Ordner wechseln:

```bash
git clone https://github.com/Maxi3010/python-http-client-server.git
cd python-http-client-server
```

Den lokalen Webserver starten:

```bash
python webserver.py
```

Die Beispielseite ist jetzt unter [`http://127.0.0.1:8080/`](http://127.0.0.1:8080/) erreichbar.

Ein zweites Terminal öffnen und den Client starten:

```bash
python Maximilian.py
```

Diese URL eingeben, um den Client gegen den lokalen Server zu testen:

```text
http://127.0.0.1:8080/example
```

Der Client zeigt den HTTP-Status, die Header der Antwort und eine nummerierte Liste der Links. Mit einer Nummer folgt man dem Link, mit `0` beendet man das Programm.

## Server konfigurieren

Adresse, Port und Dokumentordner lassen sich über Optionen einstellen:

```bash
python webserver.py --host 127.0.0.1 --port 9000 --directory .
```

Alle Optionen anzeigen:

```bash
python webserver.py --help
```

## Tests ausführen

Alle Tests laufen mit:

```bash
python -m unittest discover -s tests -v
```

Die Tests decken ab:

- Parsen von HTTP-Status, Headern und Body
- Dekodieren von Chunked Transfer
- Auslesen von Linktext und Linkziel aus HTML
- Zusammenspiel von Client und Server
- Antworten bei fehlenden Dateien
- Schutz gegen Directory Traversal

## Technische Hinweise

Der Client baut die HTTP/1.1-Anfragen bewusst selbst zusammen, damit der Austausch im Netzwerk sichtbar und nachvollziehbar wird. Es ist ein Lernprojekt und kein Ersatz für HTTP-Bibliotheken wie `urllib3` oder `requests`.

Der mitgelieferte Server ist für lokale Entwicklung und Vorführungen gedacht. Für den produktiven Einsatz gehört ein etablierter Anwendungs- oder Webserver mit passenden Sicherheitsmaßnahmen her.

## Lizenz

Der Quellcode, der auf dem bereitgestellten Starter-Projekt aufbaut, steht unter der BSD-3-Clause-Lizenz. Details in [LICENSE](LICENSE).
