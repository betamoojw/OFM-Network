### WiFi

**WiFi-Schnittstelle** (Seite *Netzwerk > Allgemein*): Nur bei Geräten mit WiFi-Schnittstelle auf *Ja* stellen; dann erscheint die Seite *WiFi*. Bei Geräten ohne WiFi-Schnittstelle bleibt die Einstellung auf *Nein*, die WiFi-Einstellungen hätten dort keine Wirkung. Applikationen mit Gerätetyp-Auswahl können sie festlegen (z. B. NeoPixel: bei Geräten mit WiFi fest auf *Ja*).

**WiFi-Betriebsart: zwei Einsatzfälle**

- *Mit vorhandenem WiFi verbinden* – **kein Netzwerkkabel, aber gutes WiFi.** Nebengebäude, Garage, Gartenhaus oder ein Altbau, in dem sich kein Kabel nachziehen lässt. Das Gerät meldet sich im bestehenden WiFi an; Geräte mit KNX IP kommunizieren darüber auch mit KNX. Ein IP-Router bindet so seine TP-Linie als weitere Linie an; über eine IP-Schnittstelle lässt sich die Linie programmieren und visualisieren.
- *Eigenes WiFi (Access Point)* – **noch gar kein Netz.** Baustelle, Erstinbetriebnahme, Service vor Ort. Das Gerät spannt ein eigenes, passwortgeschütztes WiFi auf (Adresse 10.42.0.1). Das Notebook wählt sich ein und erreicht das Gerät ohne Kabel und ohne Hausnetz. Bei Geräten mit KNX IP läuft die Programmierung darüber; über einen IP-Router oder eine IP-Schnittstelle auch die der angeschlossenen Linie.

Nur eine Betriebsart zur Zeit: Das Gerät arbeitet entweder als Teilnehmer in einem WiFi oder als eigenes WiFi.

**Funkqualität bestimmt die Übertragung**

Entfernung, Wände, Decken und andere Netze auf demselben Kanal kosten Signal; ein Verteiler aus Metall dämpft stark. Bei schwachem Signal kommen Telegramme später an oder gehen verloren. Deshalb am Einbauort auf gute WiFi-Abdeckung achten.

- Signal mindestens *gut* (−65 dBm oder besser). Anzeige unter *WiFi-Netze suchen* und auf der Seite *WiFi* der Weboberfläche.
- Standort prüfen: Die Seite *WiFi* der Weboberfläche zeigt Signalverlauf, Antwortzeit und Verluste zum WiFi-Router.
- KNX IP Routing nutzt Multicast: Darüber laufen die Gruppentelegramme von KNX-IP-Geräten und die Verbindung von Router zu Router. Diese Telegramme sendet das WiFi in der Regel ohne Wiederholung; ein schwaches Signal führt hier zuerst zu Verlusten. Tunneling-Verbindungen (Programmierung, Visualisierung) wiederholt das WiFi bei Bedarf.

**LED-Anzeige**

Auf der Seite *LEDs*, Abschnitt *Info LEDs*, lässt sich einer Info-LED die Funktion **WiFi-Status** zuweisen:

- **grün:** verbunden, Signal *gut* oder *sehr gut*
- **gelb:** verbunden, Signal *mittel*
- **orange, blinkt langsam:** verbunden, Signal *schwach*
- **rot, blinkt:** kein WiFi, das Gerät versucht es weiter
- **rot:** keine Zugangsdaten, oder das eigene WiFi startet nicht (kein Passwort)
- **blau, pulsiert:** Einrichtungs-WiFi offen
- **blau, blinkt schnell:** Prog-Modus ohne Netz: Einrichtungs-WiFi startet in 5 Sekunden
- **türkis:** eigenes WiFi aktiv
- **weiß, ein Blitz alle 3 Sekunden:** WiFi per Taste ausgeschaltet

Eine einfarbige LED zeigt nur das Muster: an, blinkt, ein Blitz alle 3 Sekunden bei „per Taste aus“; „keine Zugangsdaten“ bleibt dunkel. Statt zu pulsieren blitzt sie beim offenen Einrichtungs-WiFi alle 3 Sekunden zweimal.

**Tasten**

Auf der Seite *Funktionstasten* stehen zur Auswahl:

- **WLAN aus/ein umschalten**: Das Gerät verlässt das WiFi und versucht es nicht wieder, bis zum nächsten Druck, bis *Netzwerk neu starten* oder das Einrichtungs-WiFi geöffnet wird, oder bis zum Neustart. Ohne WiFi sind Tunnel, Webseite und Benachrichtigungen nicht erreichbar. Läuft ein eigenes WiFi oder das Einrichtungs-WiFi, oder fehlen die Zugangsdaten, geschieht nichts.
- **Netzwerk neu starten**: startet die Netzwerkverbindung neu, wie der Befehl `net reset`.
- **WLAN-Setup öffnen** (Prog-Taste halten): öffnet das Einrichtungs-WiFi, auch bei bestehender Verbindung; die Verbindung endet dabei. Nur, wenn das Einrichtungs-WiFi nicht abgeschaltet ist.

Am Display lässt sich *WiFi off/on* einer Aktionstaste zuordnen (Menü *Home keys*); *Net restart* gibt es dort schon.

Geräte mit Raspberry Pi Pico W als Funkmodul: Die LED auf dem Modul zeigt fest den WiFi-Zustand, unabhängig von den Info-LEDs. Sie leuchtet bei bestehender Verbindung und bei aktivem eigenen WiFi oder Einrichtungs-WiFi, blinkt beim Verbindungsaufbau und während der Netzsuche und ist aus, wenn keine Zugangsdaten eingetragen sind und kein Access Point läuft oder wenn das eigene WiFi mangels Passwort nicht startet.

Die Funktion *Netzwerkstatus* zeigt weiter den Netzwerkzustand insgesamt: grün verbunden (flackert bei Verkehr), gelb ohne Adresse (einfarbig: blinkt), rot ohne Netz (einfarbig: dunkel); dazu das Einrichtungs-WiFi ebenfalls blau (einfarbig: zwei Blitze alle 3 Sekunden) und WiFi per Taste aus mit einem weißen Blitz alle 3 Sekunden.

**Online-Funktionen**

*WiFi-Netze suchen*, *Zugangsdaten übertragen* und *Passwort übertragen* arbeiten online mit dem Gerät, bei Geräten mit TP-Anschluss auch über TP. Voraussetzung: Das Gerät ist programmiert (physikalische Adresse und Applikation geladen). Danach die Seite neu betreten.

**Zugangsdaten übertragen** und **Passwort übertragen** gehen erst, wenn das Gerät programmiert ist; danach die Seite neu öffnen.
