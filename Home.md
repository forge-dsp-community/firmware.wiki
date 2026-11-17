# Forge DSP Firmware – Dokumentation

Port der Forge-DSP-Firmware von BASCOM nach C, mit Erweiterungen. Dieses Wiki ist nur die **Übersicht**: Die
Dokumente selbst liegen versioniert im Repo unter [`docs/`](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs) und gehören zum jeweiligen Firmware-Stand.

| Ich will … | Dokument |
|---|---|
| den Forge im Browser einstellen | [Web-GUI](https://psych0d0g.github.io/forge-dsp-gui-ng/) · [Bedienen](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/README.md#bedienen-web-gui) |
| die Firmware aktualisieren | [Releases](https://github.com/psych0d0g/forge-dsp-firmware/releases) · [Bootloader und Update](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/bootloader.md) |
| wissen, was die Port-Firmware anders kann | [Änderungen gegenüber dem Original](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/port-changes.md) |
| den S/PDIF-Ausgang hinter dem DSP nutzen | [S/PDIF-Ausgang: Umbau, Einstellungen, Grenzen](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/spdif-out.md) |
| Jumper, Module oder Bausteine auf der Platine verstehen | [Hardware-Referenz](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/hardware.md) |
| Filter und EQ mit einem Audio-Interface nachmessen | [Filtertest](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/tools/filtertest/README.md) |

## Bedienen und Betrieb

- **[Änderungen gegenüber dem Original](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/port-changes.md):** alle Ergänzungen und Abweichungen mit Befehlen und
  Issue-Nummern. Die zentrale Referenz für Befehle der Port-Firmware.
- **[S/PDIF-Ausgang](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/spdif-out.md):** Port 2 als Ausgang hinter Mixer, Filtern und Laufzeit, Abtastrate,
  Lötjumper „sec.spdif“.
- **[Versorgungsspannung](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/supply.md):** Überwachung, Kalibrierung, Stummschalten bei Unterspannung.
- **[Log auf der microSD](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/log-format.md):** binäres Log, Ein- und Ausschalten, Auswertung in der GUI.
- **[Kompatibilität](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/README.md#kompatibilität):** Modelle und Platinen, die die Firmware unterstützt.

## Hardware

- **[Hardware-Referenz](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/hardware.md):** USB-Geräte, optische Ports und Module (TORX/TOTX147PL), Lötjumper
  „sec.spdif“ (O/B/I), die beiden CT7302.
- **[Bootloader](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/bootloader.md):** chip45boot3 1.0, Speicheraufteilung, Update ohne Taster.
- **[Update-Werkzeug c45b3](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/tools/c45b3-host/README.md):** Flashen vom PC mit Sicherung von Identität und Abstimmung.

## DSP

- **[TAS3108: Funktionsumfang und Spielraum](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/dsp-features.md):** Kerne, Biquads, Takte, was noch frei ist.
- **[TAS3108-Programme](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/dsp-images.md):** Aufbau der EEPROM-Images, Werkzeuge zur Analyse.
- **[Messaufbau](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/measurement.md):** Signale erzeugen, aufnehmen, auswerten.

## Entwicklung

- **[Aufbau des Repos](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/README.md#aufbau)** · **[Build-Optionen](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/README.md#build-optionen)** ·
  **[VS Code / PlatformIO](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/README.md#vs-code--platformio)**
- **[Portierungsplan](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/porting-plan.md):** Umfang und Reihenfolge der Portierung.
- **[Eine Firmware für alle Modelle?](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/single-firmware.md):** Auswertung der Unterschiede zwischen den Varianten.
- **Inventare je Variante:** aktiver BASCOM-Code für
  [V30-96ELN](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/inventory-V30-96ELN.md) · [V30-96LN](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/inventory-V30-96LN.md) ·
  [V40-96ELN](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/inventory-V40-96ELN.md) · [V40-96ELN-3](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/inventory-V40-96ELN-3.md) ·
  [V41-96ELN-3](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/inventory-V41-96ELN-3.md) · [V40-CORED8](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/inventory-V40-CORED8.md) ·
  [V41-CORED8](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/inventory-V41-CORED8.md)

## Releases

Release-Notizen je Version unter [`docs/releases/`](https://github.com/psych0d0g/forge-dsp-firmware/blob/main/docs/releases), veröffentlicht auf der
[Releases-Seite](https://github.com/psych0d0g/forge-dsp-firmware/releases). Pre-Releases (z. B. 2.7.0-beta.1) sind
Testversionen und werden von der App nicht automatisch angeboten.

## Fehler und Wünsche

Als [Issue](https://github.com/psych0d0g/forge-dsp-firmware/issues) im Firmware-Repo; Themen der GUI und der
Android-App im [GUI-Repo](https://github.com/psych0d0g/forge-dsp-gui-ng/issues).
