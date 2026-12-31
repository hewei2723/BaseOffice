# BaseOffice

[English](../README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Deutsch** · [Français](README.fr.md) · [العربية](README.ar.md)

[Website](https://office.lttac.cn/en/) · [Versionen](https://github.com/hewei2723/BaseOffice/releases) · [Fehlerberichte](https://github.com/hewei2723/BaseOffice/issues)

BaseOffice ist eine App zum Lesen und Bearbeiten von Dokumenten unter Android und HarmonyOS. Sie öffnet Office-Dokumente, PDF-Dateien, E-Books, Markdown und Quellcode. Die App verarbeitet Dateien auf dem Gerät. So lassen sich Texte auch offline lesen, durchsuchen und markieren. Bearbeiten lassen sich Word-Absätze, Tabellen, reine Textdateien und Markdown.

BaseOffice liest die älteren binären Office-Formate DOC, XLS und PPT direkt und zeigt Seiten, Arbeitsblätter und Folien im ursprünglichen Layout an. Dafür sind weder eine vorherige Konvertierung noch Microsoft Office oder WPS Office erforderlich.

Dieses Repository enthält Installationspakete, Versionshinweise und den Issue-Tracker. BaseOffice ist kostenlos und werbefrei. Der Quellcode ist nicht öffentlich. Zum Lesen lokaler Dateien ist keine Anmeldung erforderlich.

## Bildschirmansichten

| Startseite | Dateiverwaltung | Excel |
| :---: | :---: | :---: |
| [![Zuletzt geöffnete Dokumente auf der Startseite](../media/appgallery/en/01-home.png)](../media/appgallery/en/01-home.png) | [![Dateien und Ordner in BaseOffice verwalten](../media/appgallery/en/02-files.png)](../media/appgallery/en/02-files.png) | [![Excel-Tabelle mit einer Wanderroute](../media/appgallery/en/03-office.png)](../media/appgallery/en/03-office.png) |

| E-Books | Markierungen und Notizen | Quellcode |
| :---: | :---: | :---: |
| [![Leseansicht eines EPUB-Buchs](../media/appgallery/en/04-reading.png)](../media/appgallery/en/04-reading.png) | [![Anmerkungen zu einer ausgewählten Textstelle](../media/appgallery/en/05-notes.png)](../media/appgallery/en/05-notes.png) | [![Quellcode mit Syntaxhervorhebung](../media/appgallery/en/06-text.png)](../media/appgallery/en/06-text.png) |

## Installation

| Plattform | Mindestversion | Download |
| --- | --- | --- |
| Android | Android 5.0 | [APK von der offiziellen Website](https://office.lttac.cn/en/) |
| Android | Android 7.0 | [Google Play](https://play.google.com/store/apps/details?id=cn.lttac.office) |
| HarmonyOS | HarmonyOS 5.0 | [Huawei AppGallery](https://appgallery.huawei.com/app/detail?id=cn.lttac.office) |

Der Android-Paketname lautet `cn.lttac.office`. Die APK auf der offiziellen Website ist etwa 4 MB groß.

## Kompatibilität mit älteren Office-Formaten

BaseOffice liest Schriftformatierung, Bildpositionen und Tabellenstrukturen aus der Datei und verwendet diese Angaben für die Darstellung im ursprünglichen Layout.

| Format | Darstellung | Bearbeiten und Speichern |
| --- | --- | --- |
| Word (`.doc`) | Die Seitenansicht erhält Absatzformatierung, Abbildungen, Tabellen und Seitenumbrüche. | Geänderte Dokumente werden als neue `.docx`-Datei gespeichert. |
| Excel (`.xls`) | Die Rasteransicht erhält Zeilen, Spalten, Zellformate und die Aufteilung in Arbeitsblätter. | Geänderte Arbeitsmappen werden als neue `.xlsx`-Datei gespeichert. |
| PowerPoint (`.ppt`) | Text und Bilder behalten auf jeder Folie ihre relative Position. | Nur Vorschau und Bildschirmpräsentation. |

Bei Word-Dokumenten können Sie über die obere Symbolleiste zwischen dem ursprünglichen Seitenlayout und dem Lesemodus wechseln. Der Lesemodus passt die Zeilenumbrüche an die Bildschirmbreite an. Die Kartenansicht in Excel zeigt für jede Zeile die Spaltennamen und zugehörigen Werte untereinander. Für den direkten Vergleich mehrerer Zeilen steht die Rasteransicht zur Verfügung.

## Dateiformate und Funktionen

| Typ | Dateiendungen | Funktionen |
| --- | --- | --- |
| Word | `.doc`, `.docx` | Seitenlayout, Lesemodus, Gliederung, Textsuche und Absatzbearbeitung |
| Excel und Text mit Trennzeichen | `.xls`, `.xlsx`, `.xlsm`, `.csv`, `.tsv` | Mehrere Arbeitsblätter, Sortieren, Filtern sowie Bearbeiten von Zellen, Zeilen und Spalten. XLSM ist schreibgeschützt. |
| PowerPoint | `.ppt`, `.pptx` | Folienminiaturen, Zoom, Vollbildpräsentation und schrittweise Animationen |
| PDF | `.pdf` | Gliederung, Volltextsuche, Auswählen, Kopieren und Markieren von Text |
| E-Books | `.epub`, `.mobi`, `.prc`, `.azw`, `.azw3` | Inhaltsverzeichnis, Abbildungen, Fußnoten, Volltextsuche und gespeicherte Leseposition |
| Hilfedateien | `.chm` | Inhaltsverzeichnis, Text, Bilder und Volltextsuche |
| Klartext und Markdown | `.txt`, `.md`, `.log` | Textbearbeitung, Kapitelerkennung in TXT-Dateien, Tabellen, Formeln und lokale Bilder in Markdown |
| Quellcode und Konfigurationsdateien | `.py`, `.js`, `.kt`, `.json`, `.xml`, `.ini`, `.yaml` | Syntaxhervorhebung, Zeilennummern und Textbearbeitung |
| Vektorgrafiken | `.svg` | Offline-Anzeige, Zoom und Hintergrundauswahl |

### Hinweise zur Kompatibilität

- Bei Excel-Formeln zeigt BaseOffice die in der Datei gespeicherten Ergebnisse an. Die App berechnet Formeln nicht neu.
- Bei PowerPoint-Präsentationen werden einige komplexe Übergänge vereinfacht. Eingebettete Audio- und Videodateien werden nicht abgespielt.
- Das Durchsuchen und Kopieren von PDF-Text setzt eine Textebene voraus. Reine Bildscans erfordern vorher eine Texterkennung (OCR).
- Passwortgeschützte Word-, Excel-, PowerPoint- und PDF-Dateien lassen sich nach Eingabe des Passworts schreibgeschützt öffnen.

## Dateiverwaltung und lokale Verarbeitung

Dateien lassen sich über die Dateiauswahl des Systems oder über „Öffnen mit“ in Dateimanagern, E-Mail-Apps und Messengern öffnen. Die Startseite ordnet Dokumente nach dem letzten Zugriff, nach Ordner oder Dateityp. Die Suche erfasst Dateinamen und Inhalte.

BaseOffice analysiert, formatiert und durchsucht Dokumente lokal. Die App lädt sie zur Verarbeitung auf keinen Server hoch. Die Suche nach Updates und Git-Vorgänge mit entfernten Repositorys wie Klonen, Pull und Push benötigen eine Netzwerkverbindung. [Datenschutzerklärung](https://liteoffice.hewei2723.workers.dev/)

## Feedback

Fehlerberichte und Funktionswünsche können Sie über [GitHub Issues](https://github.com/hewei2723/BaseOffice/issues) einreichen. Geben Sie bei Kompatibilitätsproblemen Gerät, Betriebssystem- und App-Version, Dateiformat, Schritte zur Reproduktion sowie das erwartete und tatsächliche Ergebnis an. Nennen Sie bei Layoutfehlern auch die Seite, das Arbeitsblatt oder die Zelle. Entfernen Sie vertrauliche Daten aus Screenshots und Beispieldateien.
