# Lotro Enhanced

*[English version](README.md)*

Ein eigener Launcher für **Der Herr der Ringe Online** mit eingebautem Grafik-Mod und
Plugin-Manager. Er meldet dich an, aktualisiert das Spiel und startet es. Außerdem kann er Gras
auf viel größere Entfernung zeigen und Gelände-Sichtweite, LOD und Texturen verbessern.

> **Achtung: Dieses Programm benutzt [Frida](https://frida.re).** Der Grafik-Mod hängt sich mit
> Frida an den laufenden Spiel-Client und ändert Werte in dessen Speicher. Das verbieten die
> LOTRO-Nutzungsbedingungen, auch wenn es nur um Grafik geht. Das Risiko einer Kontosperre trägst
> du. Weil Frida sie braucht, fragt Windows beim Start des Launchers nach Administratorrechten.

## Funktionen

### Launcher

- Anmeldung wie beim offiziellen Launcher: Konto-Login, Welt-Status, Login-Warteschlange.
- **Passwort merken** speichert dein Passwort mit Windows-DPAPI verschlüsselt. Es geht nur per
  HTTPS an den offiziellen Login-Server.
- **Patchen** mit dem Patch-Client des Spiels, so wie der offizielle Launcher. Vor jedem
  Spielstart sucht der Launcher nach Updates (abschaltbar), oder du startest es von Hand.
- Beim ersten Start findet er deine LOTRO-Installation selbst: Registry, Standardorte,
  Steam-Bibliotheken, dann eine Suche über alle festen Laufwerke.
- Oberfläche auf Deutsch und Englisch.

### Grafik-Mod

- **Gras-Weite:** 3 bis 24 Landblöcke (1 Block ≈ 160 m) statt der kurzen Standard-Weite des
  Spiels.
- **Gras-Dichte**, auf Wunsch in der Ferne ausgedünnt, um FPS zu sparen.
- **Gelände weiter hochauflösend:** Der detaillierte Gelände-Ring reicht bis zu 24 Landblöcke
  weit.
- **Gelände-Qualität maximal:** Material, Schatten, Beleuchtung, Fern-Normalmaps und ein weicher
  Übergang zwischen nah und fern.
- **Scharfe Texturen:** maximales Texturdetail, 16x anisotroper Filter, stärkerer Mip-Bias.
- **Ferne Bäume in 3D** (experimentell).
- **Presets:** Leistung, Ausgewogen, Qualität und Maximum.
- Jederzeit bei laufendem Spiel ein- und ausschaltbar. Beim Ausschalten werden alle
  Originalwerte wiederhergestellt.
- Feineinstellung im Spiel über das Fenster `/gras` und Chat-Befehle. Die kommen von einem
  Plugin, das zum Launcher gehört; der Launcher installiert es für dich.

| Preset | Gras-Weite | Dichte | Ausdünnen | Gelände-Weite | Gelände-Qualität | Texturen | Bäume 3D |
|---|---|---|---|---|---|---|---|
| Leistung | 8 | 70 % | an | 10 | normal | normal | aus |
| Ausgewogen | 12 | 100 % | an | 14 | max | normal | aus |
| Qualität | 14 | 100 % | an | 16 | max | normal | an |
| Maximum | 20 | 100 % | aus | 24 | max | scharf | an |

### Plugin-Manager

- Zeigt deine installierten LOTRO-Plugins mit Version und Status und findet Updates.
- **Online-Katalog** von lotrointerface.com mit Suche und Kategorien. Benötigte Plugins werden
  beim Installieren mit installiert.
- Installiert Plugins aus ZIP-Dateien, die du selbst heruntergeladen hast.
- Entfernte Plugins landen im Papierkorb, ihre Einstellungen bleiben erhalten.

## Installation

Es gibt zwei Versionen:

- **Installer** (`LotroEnhanced-Setup.exe`): installiert ohne Administratorrechte in deinen
  Benutzerordner (auf Wunsch für alle Benutzer) und legt Verknüpfungen im Startmenü und auf dem
  Desktop an.
- **Portabel** (`LotroEnhanced.exe`): eine einzelne Datei, keine Installation nötig.

Beide bringen alles mit, was sie brauchen, auch Python und Frida.

**Einmalig im Spiel:** Stell das Plugin `LotroEnhancedGras` im Plugin-Manager des Spiels
(`/pluginmanager`) auf automatisch laden. Daran erkennt der Launcher, dass dein Charakter in der
Welt ist, und erst dann hängt er den Grafik-Mod an.

## So funktioniert der Grafik-Mod

Das Plugin im Spiel speichert deine Einstellungen in einer PluginData-Datei. Das Frida-Skript
liest diese Datei jede Sekunde und wendet Änderungen sofort an. Es ändert:

- die Gras-Einstellungen und die Gras-Engine sowie die Zahl der Landblöcke, die rund um deinen
  Charakter geladen bleiben
- die Streaming-Radien und Qualitätswerte des Geländes
- die Textur-Einstellungen samt Mip-Bias
- LOD und die fernen 2D-Bilder von Bäumen

Es bewegt deinen Charakter nie und schickt nichts über das Netzwerk. Wenn du den Mod ausschaltest
oder den Launcher schließt, gehen alle Werte auf den vorherigen Stand zurück. Eine Ausnahme: Das
höhere Landblock-Limit setzt das Spiel erst beim Neustart zurück.

Vor dem Anhängen prüft das Skript jede Spielfunktion, die es benutzt. Passt nach einem
Spiel-Patch etwas nicht mehr, ändert es nichts und zeigt einen Fehler. Passt nur der
Sichtweiten-Teil nicht mehr, läuft das Gras trotzdem weiter.

**Unterstützte Spiel-Builds:** `5003.0071.5193.4024` (aktuell), `5002.0071.4768.4019`

## Leistung

Die Gras-Weite kostet die meisten FPS: Bei Weite R verwaltet das Spiel (2R+1)² Landblöcke, bei
12 also 625 und bei 16 schon 1.089. Über 16 sieht man kaum noch mehr. In Städten wie Bree oder
Minas Tirith ist es am teuersten. Danach kommt die Gelände-Weite; über etwa 16 bis 20 Blöcke
wird das Bild kaum besser.

Bei wenig FPS in dieser Reihenfolge zurückdrehen: Gras-Weite, Gelände-Weite, scharfe Texturen.
