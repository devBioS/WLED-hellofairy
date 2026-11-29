# Hello Fairy 2-wire on ESP32-WROOM-32

This WLED 16.0.1 fork adds a native RGB output for the 400-pixel Action Hello Fairy curtain. It targets a classic ESP32-WROOM-32 with 4 MB of flash. The default output is GPIO18. The driver continuously sends the measured 400-pixel frame and its 259-pixel repeat block, including when the picture is black.

## English quick start

1. **Flash the ESP32.** Download `firmware.factory.bin` from this fork’s [releases](https://github.com/devBioS/WLED-hellofairy/releases) for a first USB flash. Disconnect the curtain, substitute your serial port, and run the command below. For a manual WLED OTA update on a classic ESP32 with compatible partitions, use `firmware.bin`.
2. **Connect the controller.** On the tested KR-026-R1 board, the SMD resistor marked `511` was removed to disconnect the original gate driver. GPIO18 was then connected through a separate 510 Ω series resistor to the gate-side pad. The ESP32 and original controller share ground. The ESP32 can be powered separately by USB and the curtain uses its original power stage. Verify the pad and idle state on your board before connecting it. The German section below also describes a proposed 74AHCT125 setup.
3. **Configure WLED.** Under **LED Preferences**, select **Hello Fairy 2-wire**, **RGB**, 400 pixels, and GPIO18 or your chosen output GPIO. For one 20 × 20 panel, set the first pixel to **Top / Right**, select **Vertical**, and leave **Serpentine** off.
4. **Optional Art-Net input.** In **Sync Interfaces → Network DMX input**, select **Art-Net**, **Multi RGB**, and DMX start address 1. Match the sender’s start universe and use three consecutive universes of 510, 510, and 180 channels.

```sh
esptool.py --chip esp32 --port /dev/ttyUSB0 write_flash 0x0 firmware.factory.bin
```

For a source build, run `npm ci`, `npm run build`, and `pio run -e esp32dev_hellofairy` from the repository root. Run `pio run -e esp32dev_hellofairy -t factory` to generate the merged USB image.

## Deutsche Anleitung


Diese WLED-Variante steuert den 400-Pixel-Vorhang über den nativen Ausgang **Hello Fairy 2-wire** (Typ 36). Der Build verwendet WLED v16.0.1 (29b389df), Arduino-ESP32 2.0.18 und ESP-IDF 4.4.8 für den klassischen ESP32 mit 4 MB Flash. Neue Konfigurationen starten mit GPIO18, 400 Pixeln und RGB. Eine bestehende WLED-Konfiguration im Flash hat Vorrang.

## Bauen und flashen

Die folgenden Befehle im WLED-Verzeichnis ausführen.

```sh
npm ci
npm run build
pio run -e esp32dev_hellofairy
pio run -e esp32dev_hellofairy -t factory
```

Die Anwendungsdatei `.pio/build/esp32dev_hellofairy/firmware.bin` eignet sich für WLEDs manuelles OTA-Update auf dem klassischen ESP32 mit passender Partitionierung. Für den USB-Erstflash enthält `firmware.factory.bin` im selben Verzeichnis Bootloader, Partitionen, OTA-Initialisierungsdaten und Anwendung. Der Factory-Target liest die Offsets und Flashparameter aus der PlatformIO-Umgebung. Für diesen Build sind das Bootloader `0x1000`, Partitionstabelle `0x8000`, `boot_app0.bin` bei `0xe000` und Anwendung `0x10000`.

Den Vorhang vor einem ausdrücklich freigegebenen USB-Flash trennen.

```sh
esptool.py --chip esp32 --port /dev/ttyUSB0 write_flash 0x0 .pio/build/esp32dev_hellofairy/firmware.factory.bin
```

Mit PlatformIO kann derselbe Erstflash über `pio run -e esp32dev_hellofairy -t upload --upload-port /dev/ttyUSB0` ausgeführt werden. Vor einem Wechsel von einer anderen Firmware vorhandene Einstellungen und Presets sichern.

## Anschluss an KR-026-R1

**Erprobter Aufbau am getesteten KR-026-R1.** Der mit `511` markierte SMD-Widerstand in der ursprünglichen Gate-Ansteuerung wurde ausgelötet. GPIO18 wurde über einen separaten 510-Ω-Serienwiderstand mit dem gate-seitigen Anschluss verbunden. Mit dieser direkten 3,3-V-Ansteuerung funktionierte die WLED-Ausgabe laut Hardwaretest am Vorhang einwandfrei. Die genaue MOSFET-Bestückung kann bei anderen Platinen abweichen.

Die folgenden Schritte beschreiben den ursprünglich vorgesehenen Aufbau mit dem 74AHCT125.

1. Originalcontroller spannungsfrei machen. Den ursprünglichen Gate-Treiber elektrisch vom Q1-Gate trennen und die Zuordnung der Anschlüsse nachmessen. Die genaue Bestückung von Q1 ist unbekannt.
2. ESP32 separat über USB versorgen. GND von ESP32, 74AHCT125 und Controller verbinden. Den 74AHCT125 aus einer stabilen 5-V-Schiene mit lokaler Abblockung versorgen. Die 12-V-Einspeisung bleibt am Versorgungseingang des Originalcontrollers.
3. GPIO18 an den Eingang eines nichtinvertierenden 74AHCT125-Kanals anschließen. Einen Pulldown am Eingang und den Gate-Pulldown vorsehen. Den Ausgang über den vorhandenen Gate-Serienwiderstand an Q1 führen. Den aktiven Low-Eingang `/OE` zunächst deaktiviert halten und erst nach Prüfung der Signale aktivieren. Unbenutzte Kanäle deaktivieren und ihre Eingänge auf einen definierten Pegel legen.
4. L+ und L1− bleiben am vorgesehenen Vorhanganschluss der Originalplatine. L2− bleibt frei. GPIO18 und der 74AHCT125 führen ausschließlich das Gate-Steuersignal.

Gate HIGH entspricht drain LOW am L1−. Die Firmware gibt bereits Gate-Polarität aus. Beim Reset hält die Beschaltung das Gate LOW, solange der ESP32-Pin hochohmig ist. Der Treiber setzt den Ausgang vor dem RMT-Start auf LOW und nach dem Stoppen wieder auf LOW. Der erste gesendete Zyklus enthält schwarze RGB-Daten.

## WLED konfigurieren

- Unter **LED Preferences** den Typ `Hello Fairy 2-wire`, Farbreihenfolge `RGB`, Startindex 0 und `GPIO18` oder einen freien ausgangsfähigen GPIO wählen. Die Firmware akzeptiert einen Hello-Fairy-Ausgang mit exakt 400 Pixeln und ohne übersprungene LEDs.
- Unter **2D Configuration** eine einzelne `2D Matrix` mit 20 × 20 Pixeln einrichten. Erster Pixel `Top / Right`, Orientierung `Vertical`, Serpentine aus, Offset 0/0. Das entspricht der Referenzzuordnung `index = (19 - x) * 20 + y` auf der Vorderseite. Die Option `Reversed` am Bus bleibt aus. Für dieselbe Zuordnung keine zusätzliche LED-Map anlegen.
- Unter **Sync Interfaces → Network DMX input** den Typ `Art-Net`, DMX-Modus `Multi RGB`, DMX-Startadresse 1 und Realtime LED offset 0 setzen. Das Start-Universe über die tatsächliche Nummer im Sender abstimmen. Nach einer Port- oder Universe-Änderung WLED neu starten. Für einen Test in physischer Reihenfolge `Use main segment only` und `Respect LED Maps` deaktivieren.

| Universe relativ zum Start | Pixelindices | DMX-Kanäle |
| --- | --- | --- |
| 0 | 0–169 | 510 |
| 1 | 170–339 | 510 |
| 2 | 340–399 | 180 |

Auszug aus den passenden Einstellungen in `cfg.json`. In einer vorhandenen Konfiguration die entsprechenden Felder übernehmen und das Start-Universe bei Bedarf ändern.

```json
{
  "hw": {
    "led": {
      "total": 400,
      "ins": [{"type": 36, "pin": [18], "start": 0, "len": 400, "order": 1,
               "rev": false, "skip": 0, "ref": true, "drv": 0, "ledma": 0, "maxpwr": 0}],
      "matrix": {"mpc": 1, "panels": [
        {"b": false, "r": true, "v": true, "s": false, "x": 0, "y": 0, "w": 20, "h": 20}
      ]}
    }
  },
  "if": {
    "live": {"en": true, "port": 6454, "mc": false, "mso": false, "rlm": false,
             "dmx": {"uni": 1, "addr": 1, "mode": 4}}
  }
}
```

WLEDs Effekt-, Segment- und Echtzeitpfade behalten ihre vorhandene Verarbeitung. Der Bus erhält die gemappten RGB-Pixel aus WLEDs normaler Ausgabe. Art-Net, sACN und DDP verwenden dieselbe Ausgabepipeline.

## Signal und Speicher

Die V13-Referenz startet den Standardmodus direkt mit einem ununterbrochenen Messzyklus. Die Cold-Start-Anforderungen der Pixel sind laut Originalprojekt offen. Der Treiber wiederholt den gemessenen V13-Zyklus mit `00 01`, 400 RGB-Pixeln, erneutem Marker und Präfix, 259 wiederholten RGB-Pixeln und den gemessenen Guard-Intervallen. RGB-Bytes sind MSB-first. Unveränderte Bits behalten ihre individuellen Messwerte. Für geänderte Bits gelten die V13-Ersatzwerte 35/28 bzw. 59/66 bei 12 MHz. Die Umrechnung trägt die Rundungsphase über alle RMT-Nachfüllungen und Zyklen weiter.

Legacy-RMT läuft auf Kanal 4 mit vier 64-Symbol-Blöcken und 40 MHz APB/2. Der Translator schreibt bis zu 128 neue Symbole je Nachfüllinterrupt und hält eine einzige Transaktion offen. Die kürzesten Symbolfolgen bieten etwa 0,66 ms pro halbem Puffer. Das ISR-Programm liegt im IRAM und liest Messdaten und Frame-Slots aus internem RAM. NeoPixelBus kann in dieser Variante die RMT-Kanäle 0–3 sowie WLEDs übrige unterstützte digitale Schnittstellen verwenden.

Drei Änderungsbitmaps erlauben einen aktiven, einen veröffentlichten und einen gerade beschriebenen Frame. Der Translator übernimmt nur am Anfang des vollständigen Zyklus. Bei schnellerem Eingang können Zwischenbilder entfallen. Der persistente Buszustand, die gepackte Referenz und der Translator-Scratch belegen zusammen rund 24 KiB internes RAM, zusätzlich zu den regulären WLED-Pixelpuffern. Die Helligkeit wird vor der Quantisierung auf die erprobten 0–31 pro RGB-Kanal angewendet. WLEDs modellbasierte Stromschätzung ist für diesen Bustyp deaktiviert. Die Originalversorgung und Leistungsstufe müssen für den Vorhang ausgelegt sein.

## Prüfablauf

1. Zuerst GPIO18 und den Pegelwandlerausgang bei getrenntem Gate gegen GND messen. Reset, Start und Buswechsel prüfen. Am Gate und Pin müssen die Pulse gleich gepolt sein. Bei GPIO18 etwa 3,3 V, nach dem 74AHCT125 etwa 5 V erwarten.
2. Anschließend Gate und L1− gleichzeitig messen. Auf dem Gate beginnt der Block mit einem etwa 39 µs langen HIGH-Marker, auf L1− mit LOW. Bei einem Datenbit folgen am Gate LOW und HIGH aufeinander. Für 0 liegen die Nominalwerte bei 2,92 µs LOW und 2,33 µs HIGH. Für 1 liegen sie bei 4,92 µs LOW und 5,50 µs HIGH. Die gemessenen Einzelwerte variieren leicht.
3. Mit mindestens 24 MS/s mehrere vollständige Wiederholungen aufzeichnen. `00 01`, die 400/259-Pixelblöcke und die übereinstimmenden ersten 259 Pixel dekodieren. Die Wiederholung bei statischer Farbe und bei ausgeschaltetem WLED-Bild prüfen. Das Signal über mehrere Minuten unter WLAN-Last beobachten, auch beim Laden der GUI und beim Speichern von Presets. Auf doppelte oder ausgelassene Pulsfolgen achten.
4. Farben einzeln, Helligkeitsstufen und die vier Ecken der Matrix prüfen. Bei aktivierter Art-Net-Konfiguration `python3 tools/hellofairy/artnet_test_pattern.py <IP> --universe 1` ausführen. In physischer Reihenfolge müssen 170 rote, 170 grüne und 60 blaue Pixel erscheinen. Besonders die Übergänge 169/170 und 339/340 prüfen.

## Encoder-Vergleich auf dem Host

Für den Vergleich das unten verlinkte Originalprojekt neben dem WLED-Fork unter `../references/HelloFairy` auschecken. Der Test verwendet die angegebene V13-Revision.

```sh
c++ -std=c++17 -O2 -Wall -Wextra -Werror \
  -I wled00 -I ../references/HelloFairy/firmware/esp32/led_gordijn_signal_lab_v13 \
  tools/hellofairy/protocol_test.cpp -o /tmp/hellofairy-protocol-test
/tmp/hellofairy-protocol-test
```

Der Test vergleicht alle 31.702 Messwerte der gepackten Referenz. Schwarz, V13-Modi 4–9 und Zufallsbilder ergeben insgesamt 77 Zyklen mit 2.441.054 verglichenen Pulsdauern und RMT-Ticks. Er prüft außerdem alle 65.536 Kanalwert-/Helligkeitskombinationen. Die Quelle ist **Hello Fairy Signal Lab V13**, Revision `bbe1720ed2b46b9dbe7aae7b5a3e521a809993f4`. Der originale MIT-Lizenztext liegt beim portierten Code. [Hello-Fairy-Originalprojekt](https://github.com/hahavideoproductions-dev/Action-Hellofairy-two-wire-led-curtain) · [MIT-Lizenz](../wled00/src/hellofairy/LICENSE)


## Verifizierung

- Unveränderter Referenzbuild `esp32dev` erfolgreich. PlatformIO meldete 81.512 von 327.680 Bytes statischem RAM und 1.298.161 von 1.572.864 Bytes Flash für die Anwendung.
- Hello-Fairy-Build, Factory-Target und Standardbuild mit dem integrierten Quellcode erfolgreich. PlatformIO meldete für Hello Fairy 1.319.625 von 1.572.864 Bytes Flash (83,9 Prozent) und 81.544 von 327.680 Bytes statisches RAM (24,9 Prozent). RMT-Callback und ISR-Nachfüllpfad wurden im Linkergebnis im IRAM verifiziert.
- Hostvergleich mit dem Originalencoder erfolgreich. Ein Hosttest mit WLEDs `handleDMXData()` und einem Test-Doppel für die Pixelausgabe prüfte die drei Art-Net-Kanalbereiche bis zur Übergabe an den Encoder.
- Chromium mit simulierten WLED-Antworten prüfte Typauswahl, feste Länge, Farbreihenfolge, GPIO-Wechsel und Formularvalidierung.
- `npm run build` lief erfolgreich. Die unveränderte WLED-Webtestsuite enthält zeitabhängige Prüfungen für die generierten Header.
- Die WLED-Ausgabe am Vorhang wurde mit direkter Ansteuerung von GPIO18 über 510 Ω am KR-026-R1 praktisch bestätigt. Oszilloskopmessungen zum Bootverhalten, zur elektrischen Polarität und zur Signalkontinuität unter WLAN-Last stehen noch aus.
