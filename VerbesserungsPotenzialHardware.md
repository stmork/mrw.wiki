# Verbesserungspotenzial der Hardware-Module

  * Redesign als SMD 

## CAN-Knoten

  * Flinke Sicherung zum Schutz der Hardware 
  * Schutzdiode gegen falsche Polung 
  * Montagelöcher 
  * 6-pol. SPI-Anschluss 
  * Steckkontakte statt Schraubanschlüsse 
  * Freilaufdiode bei LM7805 

### Verwendung des AT90CAN

Da der AT90CAN 53 IO-Pins hat, würden sich mehr Ports ergeben. Der CAN-Controller ist integriert und muss nicht über SPI angesteuert werden. Ferner entfällt damit ein IC samt externer Interrupt-Leitung. Grob wären die Ports folgendermaßen verfügbar: 

  * CAN 
    * PD5 (TXCAN) 
    * PD6 (RXCAN) 
  * SPI 
    * PB0 (SS) muss als Ausgang programmiert werden. Daher bietet sich hier das BUSY-Flag an (LED gelb). 
    * PB1 (SCLK) 
    * PB2 (MOSI) 
    * PB3 (MISO) 
  * Serielles Interface 
    * PB4 Data 
    * PB5 Clock 
    * PB6 Set 
  * sonstiges 
    * PB7 ID-Taster 
    * PG2 Config-Jumper 
    * PG3 Ready-Flag (LED grün) 
    * PG4 CAN-Error/Flash (LED gelb) 
  * Port 0 (PA0 - PA7) 
  * Port 1 (PC0 - PC7) 
  * Port 2 (PD0 - PD4, PD7, PG0 - PG1) 
  * Port 3 (PE0 - PE7) 
  * Port 4 (PF0 - PF7) 

## Gleismodul

  * Montagelöcher 

## Magnetantriebsmodul

  * Montagelöcher 
  * 3,3 kOhm für Mindestverbrauch am LM7818 auf der 18V-Seite, evtl. mit LED 
  * Freilaufdiode bei LM7818 

## Lichtsignalmodul

  * Montagelöcher 
  * evtl. Speicherkondensator auf der 12V-Seite 

## Beleuchtungsmodul

  * Montagelöcher 
  * evtl. Speicherkondensator auf der 12V-Seite 
