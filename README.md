# sjasa.de · Statische Startseite

Der aktuelle Stand besteht aus einer deutschen [HTML-Startseite](index.html) mit dem Hinweis „Seite im Aufbau.“ Es gibt keinen Build-Schritt und keine Datenbank. Die folgenden Schritte prüfen die Datei lokal. Öffentliche Bereitstellung, Domainzuordnung und HTTPS werden separat geprüft.

## Was zeigt das Projekt?

Du siehst an einer kleinen Seite, wie Browser, HTML-Datei und Webserver zusammenspielen. Die HTML-Datei liefert Überschrift und Inhalt. Der lokale Webserver liefert sie über HTTP aus. Damit kannst du eine Änderung an der Seite beobachten und von Problemen bei der Auslieferung unterscheiden.

**Erste Vorschau** · Lade über **Code → Download ZIP** das Projekt herunter und entpacke es. Öffne `index.html` per Doppelklick. Du solltest den Seitennamen und den Hinweis „Seite im Aufbau.“ sehen. Für den folgenden HTTP-Test brauchst du zusätzlich Python 3. Prüfe mit `python --version` oder auf Systemen mit getrenntem Programmnamen mit `python3 --version`, welcher Befehl eine Python-3-Version meldet. Verwende denselben Befehl beim Serverstart unten.

## Lokal nachbauen

1. Die Datei `index.html` in einen neuen, leeren Ordner kopieren. Mit einem Texteditor kontrollieren, dass die Zeichenkodierung UTF-8 und das mobile Viewport-Metatag vorhanden sind.
2. In einem Terminal in den Ordner wechseln. Mit Python 3 den Server starten. Ersetze `python` bei Bedarf durch `python3`.

```sh
python -m http.server 8080 --bind 127.0.0.1
```

3. `http://127.0.0.1:8080/` öffnen. Seitentitel und Hauptüberschrift müssen `sjasa.de` und der Absatz „Seite im Aufbau.“ anzeigen. In einem zweiten Terminal mit `curl -I http://127.0.0.1:8080/` HTTP 200 und HTML als Inhaltstyp prüfen. Unter Windows `curl.exe` wählen.
4. In einer Arbeitskopie den Absatz ändern, speichern und neu laden. Bei 404 den Startordner und die Schreibweise von `index.html` kontrollieren. Bei einer schmalen Fensterbreite prüfen, ob sich die Seite ohne horizontales Scrollen lesen lässt.
5. Mit Strg+C beenden. Die ursprüngliche Datei aus der unveränderten Kopie wiederherstellen.
