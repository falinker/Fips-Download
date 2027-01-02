<img src="bilder/fips.png" alt="Fips, ein Eichhörnchen" width="96">

# Fips

**F**inanzen · **I**nvestieren · **P**lanen · **S**paren

Ein Finanzprogramm für Mac und Windows. Deine Daten bleiben auf deinem Rechner, verschlüsselt mit deinem Passwort.

## Herunterladen

| | Datei | Läuft auf |
|---|---|---|
| **Mac** | [Fips-Mac.pkg](https://github.com/falinker/Fips-Download/releases/latest/download/Fips-Mac.pkg) | macOS 12 oder neuer, Apple- und Intel-Chip |
| **Windows** | [Fips-Windows.zip](https://github.com/falinker/Fips-Download/releases/latest/download/Fips-Windows.zip) | Windows 10 und 11, 64 Bit |

Lade Fips nur von dieser Seite. Die Prüfsummen stehen beim [neuesten Release](https://github.com/falinker/Fips-Download/releases/latest).

## Installieren

Mac und Windows warnen bei der Installation, weil Fips ein privates Programm ist und nicht bei Apple und Microsoft registriert. Das ist erwartet. Installiere Fips nur, wenn du die Datei von dieser Seite hast.

### Mac

1. `Fips-Mac.pkg` doppelklicken. Der Mac meldet, dass er die Datei nicht öffnet. Klicke auf „Fertig“, nicht auf den Papierkorb.
2. Öffne die Systemeinstellungen, dort „Datenschutz & Sicherheit“, und scrolle nach unten bis „Sicherheit“.
3. Dort steht, dass `Fips-Mac.pkg` blockiert wurde. Klicke daneben auf „Dennoch öffnen“. Der Knopf ist nur etwa eine Stunde nach Schritt 1 da. Fehlt er, mach Schritt 1 noch einmal.
4. Bestätige mit deinem Passwort und öffne die Datei.
5. Klicke dich durch die Installation. Sie fragt noch einmal nach deinem Passwort, weil Fips in den Ordner „Programme“ kommt.
6. Danach liegt Fips im Ordner „Programme“ und, wenn du magst, als Symbol auf dem Schreibtisch.

### Windows

In der ZIP-Datei liegt dieselbe Anleitung als `Anleitung.txt`, auch auf Englisch und Katalanisch.

1. Hält der Browser den Download zurück, behalte die Datei:
   - Edge: in der Liste der Downloads auf die drei Punkte neben der Datei, dann „Beibehalten“. Fragt Edge noch einmal: „Mehr anzeigen“, dann „Trotzdem beibehalten“.
   - Chrome: in der Liste der Downloads auf die Datei, dann „Trotzdem herunterladen“ oder „Beibehalten“.
2. Rechtsklick auf `Fips-Windows.zip` → „Alle extrahieren…“. Öffne den neuen Ordner.
3. `Fips-Setup.exe` doppelklicken.
4. Erscheint das blaue Fenster „Der Computer wurde durch Windows geschützt“: Klicke im Text auf „Weitere Informationen“, dann unten auf „Trotzdem ausführen“.
5. Danach fragt Windows, ob die App Änderungen am Gerät vornehmen darf (Herausgeber: Unbekannt). Klicke auf „Ja“. Fips kommt in den Ordner „Programme“, dafür braucht es diese Erlaubnis.
6. Klicke dich durch die Installation.

**Smart App Control blockiert Fips?** Dann gibt es in Schritt 4 kein „Trotzdem ausführen“. Das ist ein Schutz auf manchen Rechnern mit Windows 11, der keine Ausnahme für ein einzelnes Programm erlaubt. Fips läuft dort nur, wenn dieser Schutz ganz aus ist. Überleg dir das gut: Er prüft dann auch andere Programme nicht mehr und lässt sich je nach Windows erst nach dem Zurücksetzen des Rechners wieder einschalten. Wie es geht, steht in der `Anleitung.txt`. Bist du unsicher, lass ihn an und melde dich bei der Person, von der du Fips hast. Alles andere, auch den Virenschutz, lässt du in jedem Fall eingeschaltet.

**Der Rechner gehört deiner Firma oder Schule?** Dort kann die Installation gesperrt sein. Frag die IT.

## Erster Start

1. Fips braucht eine persönliche Lizenz. Trag deinen Namen und deine E-Mail-Adresse ein und klicke auf „Lizenz anfragen“. Dafür braucht der Rechner Internet.
2. Fips zeigt dir einen Prüfcode. Schick ihn der Person, von der du Fips hast: Daran erkennt sie deine Anfrage. Sobald sie bestätigt hat, geht es in Fips von selbst weiter. Du kannst Fips solange schließen.
3. Leg deinen eigenen Zugang an: E-Mail und Passwort. Beides bleibt auf deinem Rechner.
4. Fips stellt fünf kurze Fragen, damit es dir gleich etwas zeigen kann. Jede lässt sich überspringen.

Ohne Internet: Klicke auf „Ich habe eine Lizenzdatei oder kein Internet“, schick die Gerätenummer der Person, von der du Fips hast, und lade die Datei, die du zurückbekommst.

Merk dir dein Passwort gut: Es verschlüsselt deine Daten. Ohne Passwort und ohne Notfallschlüssel kann niemand sie wiederherstellen, auch wir nicht.

## Aktualisieren

Fips meldet neue Versionen selbst und lädt sie im Hintergrund. Ein Klick auf „Jetzt einspielen“ genügt, eine Installation ist dafür meist nicht nötig. Nur selten bittet Fips dich, die Installation noch einmal zu öffnen. Deine Daten und deine Lizenz bleiben immer erhalten. Die Suche lässt sich im Admin-Bereich unter „Programm“ abschalten; Daten von dir schickt sie nicht mit.

Hast du eine sehr alte Version (vor 4.3.0): die neue Datei von dieser Seite laden und darüber installieren. Vorher nichts löschen.

## Wenn etwas nicht klappt

- **Fips startet nicht:** Fips sagt dann, wo das Protokoll liegt: im Ordner „Fips“ in deinem Benutzerordner, unter „System“, als `protokoll.txt`. Schick es der Person, von der du Fips hast. Beträge stehen nicht darin.
- **Nach einem Update bleibt das Fenster leer:** Schließe Fips und lösche im Ordner „Fips“ in deinem Benutzerordner unter „System“ den Ordner „programm“. Fips startet dann wieder mit der installierten Version. Deine Daten liegen woanders und bleiben erhalten.
- **Die Lizenz kommt nicht:** Frag bei der Person nach, von der du Fips hast, und nenne ihr den Prüfcode.

## Entfernen

Deine Daten liegen verschlüsselt im Ordner „Fips“ in deinem Benutzerordner. Beim Entfernen bleiben sie liegen. Willst du auch sie löschen, lösche diesen Ordner. Das lässt sich nicht rückgängig machen.

- **Mac:** Fips schließen. Im Ordner „Programme“ Fips in den Papierkorb ziehen, ebenso das Symbol auf dem Schreibtisch.
- **Windows:** Einstellungen → Apps → Installierte Apps → Fips → „Deinstallieren“.

## Hinweise

- Fips ist keine Anlage- oder Steuerberatung. Alle Berechnungen sind ohne Gewähr.
- Der Quellcode von Fips ist nicht öffentlich. Alle Rechte vorbehalten.
- Lizenztexte der enthaltenen freien Software: [DRITTANBIETER.txt](DRITTANBIETER.txt)
