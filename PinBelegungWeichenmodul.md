# Pinbelegung Weichenmodul

Die Pinbelegung für die Konfiguration hängt davon ab, ob eine Weiche Endabschaltung hat oder nicht. Werden nur Weichen oder Signale ohne Endabschaltung verbaut, muss der zweite Port nicht mit einem Controller verbunden werden und bleibt unbenutzt.

![Anschlüsse Gleismodul](https://github.com/stmork/mrw/blob/master/Bilder/Trac/PinBelegungWeichenModul/AnschluesseWeichenModul.jpg?format=raw)

## Weichen ohne Endabschaltung

Kommando|Links|Rechts
--------|-----|-----
`CFGSWO`|Anschluss|Anschluss + 1

## Weichen ohne Endabschaltung

Kommando|Links|Rechts|Endlage links|Endlage rechts
--------|-----|----------|-----|-----
`CFGSWN`|Anschluss|Anschluss + 1|Anschluss + 8|Anschluss + 9
