# Pinbelegung Gleismodul

Die Konfiguration für ein Gleismodul ist denkbar einfach. Ein Gleisabschitt braucht zwei Portpins: Ein Pin für das Relais und ein Pin für die Gleisbesetztmeldung. Da ein Port acht Pins hat, sind dementsprechend vier Gleisabschnitte durch das Modul verwaltbar.

![Anschlüsse Gleismodul](https://github.com/stmork/mrw/blob/master/Bilder/Trac/PinBelegungGleismodul/AnschluesseGleismodul.jpg?format=raw)

Kommando|Relais|Besetztmeldung
--------|-----|-----
`CFGRAI`|Anschluss - 1|8 - Anschluss

Die Anschlussnummer wird als Port Nummer umgemappt. Anschluss 1 hat also immer Pin 0 für das Relais und Pin 7 für die Gleisbesetztmeldung.