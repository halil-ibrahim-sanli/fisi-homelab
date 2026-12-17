# OPNsense – Installation

## 1. Ziel

Installation von OPNsense Community Edition auf der zuvor erstellten virtuellen Maschine in VMware Workstation Pro.

## 2. Start des Installationsmediums

Die virtuelle Maschine wurde mit der eingebundenen ISO-Datei gestartet:

`OPNsense-26.7-dvd-amd64.iso`

Nach dem Start wurde die Konsolenoberfläche von OPNsense geladen.

Für die Anmeldung am Live-Installationssystem wurden folgende Zugangsdaten verwendet:

| Feld | Wert |
|---|---|
| Benutzername | `installer` |
| Passwort | `opnsense` |

Das Passwort gilt für das Installationssystem und ist nicht das später festgelegte Root-Passwort.

## 3. Installation vorbereiten

Während des Installationsvorgangs wurden folgende Einstellungen vorgenommen:

- Tastaturlayout: German
- Installationsmodus: Install UFS
- Zielfestplatte: `da0`
- Root-Passwort: individuell festgelegt

**Hinweis:** Die Auswahl von `da0` bezeichnete die virtuelle Festplatte der OPNsense-VM. Die Installation wurde nicht auf der Windows-Systemfestplatte durchgeführt.

## 4. Installation durchführen

Im Installationsmenü wurde die Option `Complete Install` ausgewählt.

OPNsense wurde anschließend auf der virtuellen Festplatte installiert.

Als Installationsdateisystem wurde UFS verwendet.

## 5. ISO-Verbindung trennen

Nach der Installation sollte die virtuelle Maschine von der installierten Festplatte starten.

Dazu wurde die Verbindung des virtuellen CD/DVD-Laufwerks zur ISO-Datei getrennt. Auch die Option `Connect at power on` wurde deaktiviert.

Beim Trennen erschien eine VMware-Warnung, dass das CD-ROM-Laufwerk vom Gastbetriebssystem gesperrt sei. Die Trennung wurde mit `Disconnect anyway and override the lock` bestätigt.

## 6. Aufgetretener Fehler

Unmittelbar nach dem Trennen der ISO-Verbindung traten wiederholt folgende FreeBSD-Fehlermeldungen auf:

`vm_fault: pager read error`

Die Meldungen wiederholten sich und die virtuelle Maschine reagierte nicht mehr normal.

Da das System nicht mehr zuverlässig bedienbar war, wurde die VM über die VMware-Oberfläche mit `Power Off` ausgeschaltet.

**Technische Einordnung:** Die Fehlermeldung trat zeitlich unmittelbar nach dem erzwungenen Trennen des virtuellen CD-ROM-Laufwerks auf. Eine eindeutige technische Ursache wurde zu diesem Zeitpunkt nicht festgestellt.

## 7. Erfolgreicher Neustart

Nach der Kontrolle der VMware-Konfiguration wurde die virtuelle Maschine erneut gestartet.

Dabei wurde überprüft, dass:

- die ISO-Verbindung weiterhin getrennt war,
- Netzwerkadapter 1 mit VMnet8 (NAT) verbunden war,
- Netzwerkadapter 2 mit VMnet2 (Host-only) verbunden war,
- die CPU-Konfiguration weiterhin 1 Prozessor mit 2 Kernen betrug.

Beim erneuten Start wurde die Anmeldemaske von OPNsense erreicht.

Die Anmeldung mit dem Benutzer `root` und dem während der Installation festgelegten Root-Passwort war erfolgreich.

Damit wurde bestätigt, dass OPNsense von der installierten virtuellen Festplatte gestartet werden konnte.

## 8. Abschaltung

Nach erfolgreicher Anmeldung wurde das Konsolenmenü angezeigt.

Die virtuelle Maschine wurde anschließend über den Menüpunkt `Power off system` ordnungsgemäß heruntergefahren.

Der aktuelle Zustand der VM ist `Powered Off`.

## 9. Ergebnis

- OPNsense erfolgreich auf der virtuellen Festplatte `da0` installiert.
- UFS als Dateisystem verwendet.
- Root-Passwort festgelegt.
- ISO-Verbindung getrennt.
- Zwischenzeitlicher FreeBSD-Fehler dokumentiert.
- VM anschließend erfolgreich von der virtuellen Festplatte gestartet.
- Root-Anmeldung erfolgreich durchgeführt.
- VM anschließend ordnungsgemäß heruntergefahren.

**Status:** Installation abgeschlossen; Netzwerkkonfiguration und Funktionstests stehen noch aus.
