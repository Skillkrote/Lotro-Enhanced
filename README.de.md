# Lotro Enhanced – Gras-Weite und Sichtweite

*[English version](README.md)*

Blendet Gras in LOTRO auf größere Entfernung ein und verbessert Gelände-Sichtweite, LOD und
Texturen. Alles stellst du **im Spiel** in einem Menü ein (`/gras`).

Abgeleitet aus dem Cinematic-Skript des `lotro-freecam-toolkit`, aber ohne Freecam, Overlay und
Objekt-Weite.

> **Achtung, Nutzungsbedingungen:** Das Frida-Skript verändert den Speicher des Spiel-Clients.
> Das verbieten die LOTRO-Nutzungsbedingungen, auch wenn es nur um Grafik geht. Das Risiko einer
> Kontosperre trägst du.

## Teile

| Datei | Aufgabe |
|---|---|
| `frida/lotro_grass.js` | Ändert die Gras-Einstellungen im Spielspeicher und lädt die Landblöcke rund um deinen Charakter nach |
| `plugin/LotroEnhanced/` | Lua-Plugin mit dem Menü. Ändert selbst nichts an der Grafik, sondern speichert nur die Werte |
| `Gras starten.bat` | Hängt das Skript an das laufende Spiel an (braucht Administratorrechte) |
| `Plugin installieren.bat` | Kopiert das Plugin in `Dokumente\The Lord of the Rings Online\Plugins` |

So arbeiten die Teile zusammen: Das Plugin schreibt
`PluginData\<Account>\AllServers\LotroEnhanced_Gras.plugindata`. Das Skript liest diese Datei
jede Sekunde und wendet Änderungen sofort an. Seinen Zustand schreibt es nach
`LotroEnhanced_GrasStatus.plugindata`, und das Menü zeigt ihn unten an.

## Launcher als EXE

- **`dist\LotroEnhanced-Setup-1.1.exe`**: Installer. Installiert ohne Admin in den Benutzerordner
  (auf Wunsch für alle Benutzer) und legt Startmenü- und auf Wunsch Desktop-Verknüpfung an.
- **`dist\LotroEnhanced.exe`**: portable Einzeldatei, braucht keine Installation.

Beim ersten Start durchsucht der Launcher den PC nach LOTRO: zuerst Registry, Standardorte und
Steam-Bibliotheken, dann alle festen Laufwerke bis fünf Ordner tief. Danach fragt er, ob das
Grafik-Plugin installiert werden soll. Bei „Nicht jetzt“ bleibt der Grafik-Mod aus. Die Suche
lässt sich unter Einstellungen → „PC nach LOTRO durchsuchen“ erneut starten.

Python, Frida, `lotro_grass.js` und das Gras-Plugin stecken in beiden. Das Plugin kopiert der
Launcher beim Spielen selbst in den Plugins-Ordner. Neu bauen mit `build\build.bat` (braucht
`py -3.13` mit `frida`, `pyinstaller` und `pillow` sowie Inno Setup 6).

## Launcher (empfohlen)

**`Lotro Enhanced starten.bat`** (oder `Lotro Enhanced.pyw`) öffnet einen eigenen Launcher, der
dich anmeldet, das Spiel aktualisiert und startet. Links findest du die Seiten **Start**,
**Grafik-Mod**, **Plugins**, **Protokoll** und **Einstellungen**, unten den Spielen-Knopf mit
Status und Fortschritt.

Steht der Schalter **Grafik-Mod** auf **AN**, macht er automatisch, was sonst die beiden
.bat-Dateien machen:

1. Er kopiert/aktualisiert das Plugin in den Plugins-Ordner.
2. Nach dem Start wartet er, bis das Plugin `LotroEnhancedGras` im Spiel geladen ist. Das ist das
   Zeichen, dass dein Charakter in der Welt ist. Deshalb das Plugin **einmalig im Plugin-Manager
   (`/pluginmanager`) auf automatisch laden stellen**.
3. Dann hängt er `frida/lotro_grass.js` an das Spiel. Ein Konsolenfenster brauchst du nicht.
   Beim Schließen des Launchers wird alles sauber zurückgesetzt (wie bei `rpc.exports.aus()`).

Falls das Plugin nicht automatisch lädt: Auf der Seite Grafik-Mod **„Jetzt anhängen“** klicken, sobald du
in der Welt bist.

**AN/AUS-Schalter:** Bei laufendem Spiel hängt AN den Mod sofort an. AUS setzt alle Werte zurück
und löst ihn. Ohne laufendes Spiel merkt sich der Schalter nur, ob der Mod beim nächsten
„Spielen“ geladen wird.

**Presets** schreiben die Werte in dieselbe Datei wie das `/gras`-Fenster. Ist der Mod angehängt,
gelten sie sofort, das Plugin im Spiel übernimmt sie in sein Fenster.

| Preset | Gras-Weite | Dichte | Ausdünnen | Gelände-Weite | Gelände-Qualität | Texturen | Bäume 3D |
|---|---|---|---|---|---|---|---|
| Leistung | 8 | 70 % | an | 10 | normal | normal | aus |
| Ausgewogen | 12 | 100 % | an | 14 | max | normal | aus |
| Qualität | 14 | 100 % | an | 16 | max | normal | an |
| Maximum | 20 | 100 % | aus | 24 | max | scharf | an |

### Plugin-Manager

Die Seite **Plugins** verwaltet alle LOTRO-Plugins in
`Dokumente\The Lord of the Rings Online\Plugins`:

- **Installiert:** Liste mit Version und Status. Updates erkennt er bei Plugins, die aus dem
  Katalog installiert wurden (Datei `.plugincompendium`, dasselbe Format wie bei OneLauncher und
  Plugin Compendium). „Entfernen“ verschiebt die Dateien in den **Papierkorb**. Die Einstellungen
  der Plugins (`PluginData`) bleiben erhalten.
- **Online-Katalog:** die Plugin-Liste von lotrointerface.com mit Suche und Kategorien.
  „Installieren“ lädt das Archiv herunter (mit MD5-Prüfung, falls angegeben), entpackt es richtig
  und installiert benötigte Plugins (z. B. Turbine Utilities) mit.
- **ZIP installieren …:** für Plugins, die du selbst heruntergeladen hast. RAR-Archive gehen
  nicht.

Neue Plugins lädt das Spiel erst nach `/plugins refresh` bzw. im Plugin-Manager des Spiels.

- Anmeldung wie beim offiziellen Launcher (GLS-Login, Welt-Status, Login-Warteschlange, Start von
  `x64\lotroclient64.exe` mit Ticket). Das Passwort geht nur per HTTPS an `gls.lotro.com`.
- „Passwort merken“ speichert es mit Windows-DPAPI verschlüsselt in
  `%APPDATA%\LotroEnhanced\launcher.json`.
- **Patchen:** Vor jedem Spielstart sucht der Launcher nach Updates (abschaltbar unter
  Einstellungen), oder du klickst unten auf **„Aktualisieren“**. Dafür benutzt er den
  Patch-Client des Spiels (`patchclient.dll`), so wie der offizielle Launcher: zweimal die
  Programmdateien, dann die Spieldaten. Der Fortschritt steht unten, die Ausgabe im Protokoll.
  Während das Spiel läuft, patcht er nicht. Eine Neuinstallation oder einen Sprachwechsel (großer
  Erst-Download) macht weiterhin der offizielle Launcher.
- Beim Start fragt Windows nach Administratorrechten, denn Frida braucht sie. Mit
  `pyw -3.13 -m launcher --no-admin` startet er ohne. Dann klappt das Gras-Anhängen evtl. nicht.
- Braucht ein Python mit `frida` (`pip install frida-tools`). Die .bat sucht es selbst.

## Benutzung ohne Launcher

1. Einmalig **`Plugin installieren.bat`** ausführen.
2. LOTRO starten und ganz einloggen. Dann `/plugins load LotroEnhancedGras` eingeben oder das
   Plugin im Plugin-Manager dauerhaft aktivieren.
3. **`Gras starten.bat`** ausführen und das Konsolenfenster offen lassen.
4. Im Spiel **`/gras`** eingeben. Es öffnet sich das Fenster:
   - **Weites Gras aktiv**: schaltet den Gras-Boost ein und aus. Bei „aus“ werden die
     Originalwerte wiederhergestellt.
   - **Gras-Weite**: 3 bis 24 Landblöcke (1 Block ≈ 160 m), Standard 12.
   - **Dichte**: 10 bis 100 %.
   - **In der Ferne ausdünnen**: Ab der halben Weite wird das Gras dünner. Das spart FPS.
   - Unten steht, ob das Skript verbunden ist und wie viele Landblöcke geladen sind.

   - **Sichtweite & Details**:
     - **Gelände weiter hochauflösend zeigen**: Der detaillierte Gelände-Ring reicht 6 bis 24
       Landblöcke weit (Standard 14). Dahinter folgt ein mittleres Band von 10 weiteren Blöcken,
       dann der normale Horizont. An.
     - **Gelände-Qualität maximal**: Material, Schatten, Beleuchtung, Fern-Normalmaps (Relief
       statt „gemalter“ Boden), weicher Übergang zwischen nah und fern. An. Beim Umschalten baut
       das Spiel das Gelände neu, ein kurzes Stocken ist normal.
     - **Scharfe Texturen**: Texturdetail und Filter auf Maximum, 16x anisotrop, Mip-Bias −2,5.
       Aus, weil es flimmern kann.
     - **Ferne Bäume in 3D** (experimentell): Ferne Bäume werden als mittleres 3D-Modell
       gezeigt, wenn eins geladen ist, sonst wie bisher als 2D-Bild. Aus.

Chat-Befehle: `/gras an`, `/gras aus`, `/gras weite 10`, `/gras dichte 80`, `/gras sicht 16`,
`/gras sicht aus`, `/gras qualitaet an|aus`, `/gras texturen an|aus`, `/gras baeume an|aus`.

**Beenden:** Im Konsolenfenster `rpc.exports.aus()` eingeben und danach das Fenster schließen.
Wenn du das Fenster einfach schließt, werden nur die Gras-Werte zurückgesetzt. Die gehaltenen
Landblöcke bleiben dann bis zum Neustart des Spiels im Speicher.

## Was im Spielspeicher geändert wird

- Grafikwerte für Gras-Weite und -Dichte sowie die Felder der Grass-Engine (Weite, Dichte,
  Ausdünnung, Bindung an den Spieler)
- Zeitbudget des Gras-Laders: 2 ms pro Frame statt 8 ms, damit es weniger ruckelt
- Landblock-Limit `cmp r10d,4` → `cmp r10d,8`. Das wird meist **erst beim Neustart des Spiels**
  zurückgesetzt.
- Landblock-Quellen und -Oberflächen rund um den Charakter werden angefordert und gehalten.
  Was weiter als Weite + 3 Blöcke entfernt ist, wird wieder freigegeben.
- Sichtweite & Details (je nach Einstellung): Gelände-Radien der Streaming-Steuerung
  (SmartBox), die Gelände-Qualitätswerte über die eigenen Setter des Spiels, Texturwerte samt
  einem Hook auf die Mip-Bias-Berechnung, `AllowLODs` und die fernen 2D-Imposter. Alles wird beim
  Beenden (`rpc.exports.aus()` oder Schließen des Launchers) auf die vorherigen Werte gesetzt.
  Passen diese Adressen nach einem Patch nicht, bleibt nur dieser Teil aus, das Gras läuft weiter.

Die Spielfigur wird nicht bewegt und das Skript schickt nichts über das Netzwerk. Auf die Platte
schreibt bzw. liest es nur die beiden PluginData-Dateien.

## Unterstützte Builds

- `5003.0071.5193.4024` (aktuell)
- `5002.0071.4768.4019`

Vor dem Start prüft das Skript die ersten Bytes jeder Funktion, die es verwendet. Passt nach
einem Spiel-Patch etwas nicht, startet es mit einer Fehlermeldung und ändert nichts. Das Skript
läuft **nicht gleichzeitig** mit den Freecam-Skripten, denn deren Hooks lassen die Prüfung
fehlschlagen.

## Leistung

Die Weite kostet die meisten FPS: Bei Weite R werden (2R+1)² Landblöcke verwaltet, bei 12 also
625 und bei 16 schon 1.089. Über 16 sieht man kaum noch mehr. In Städten wie Bree oder
Minas Tirith ist es am teuersten.

Danach kommt die Gelände-Weite. Über etwa 16 bis 20 Blöcke wird das Bild kaum besser, es
ruckelt dann vor allem mehr. Bei wenig FPS in dieser Reihenfolge zurückdrehen: Gras-Weite,
Gelände-Weite, dann „Scharfe Texturen“ ausschalten.
