# LED-Anzeige der CAN-Module

## CAN-Gateway

### Funktions-LEDs

grün|gelb|Bedeutung
----|----|---------
schnell blinkend|schnell blinkend|Testschleife bei Gateway-Boot, Alle Fehler-LEDs leuchten während dessen. 
Dauer|aus|Gateway in Betrieb 

### Fehler-LEDs

grün|rot|Bedeutung
----|---|---------
aus|aus|kein Fehler 
aus|Dauer|CAN-Bufferoverflow 
Dauer|aus|RS232-Bufferoverflow 
Dauer|Dauer|RS232-Bufferoverflow und CAN-Bufferoverflow 

## CAN-Knoten

### Funktions-LEDs

grün|gelb|Bedeutung
----|----|---------
blinkend|aus|Auf Flash-Vorgang wartend (Bootloader) 
aus|gelb|Flash-Vorgang (Bootloader) 
Dauer|blinkend|Auf Reset wartend, kein Hauptprogramm vorhanden (Bootloader) 
aus|aus|Hauptprogramm wartet auf Reset 
Dauer|aus|Hauptprogramm in Betrieb 
Dauer|Dauer|Hauptprogramm in Betrieb, CAN-Fehler aufgetreten 
