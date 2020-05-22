# Controller-Tools

Die Controller-Tools sind kleine Linux-Programme, mit denen die Controller getestet werden können. Alle Programme sprechen das serielle Device direkt an. Meistens ist das `/dev/ttyS0`, kann aber auch im Falle eines USB2SER-Dongles `/dev/ttyUSB0` heißen. Alle Tools geben die Meldungen im Klartext aus, soweit die Meldungen dem [Kommunikationsprotokoll](KommunikationsProtokoll) entsprechen. 

## canprog

Mit diesem Tool werden alle Controller mit neuer Firmware geflasht. Das Flashen geschieht über den CAN-Bootlader der CAN-Knoten. Das CAN-Gateway kann auf diesem Wege nicht geflasht werden. Die Firmware muss im üblichen Hex-Format vorliegen. 

Aufruf: 
    
    ./canprog <device> <hexfile>
    

_canprog_ greift nur schreibend auf das serielle Device zu. 

## receive

Das Tool _receive_ ist fast das wichtigste Tool. Es gibt alle über RS232 empfangenen Nachrichten im Klartext aus. Bei Verwendung der Tools _canprog_, _ping_, _reset_ und _setid_ macht es Sinn das Tool _receive_ in einer weiteren Konsole mitlaufen zu lassen. 

Aufruf: 
    
    ./receive <device>
    

_receive_ greift nur lesend auf das serielle Device zu. 

## ping

Mit dem _ping_-Tool wird jede Sekunde eine `PING`-Message via Broadcast versendet. Alle CAN-Knoten müssen demnach mit einem `PING`/`MSG_OK` antworten. 

Aufruf: 
    
    ./ping <device>
    

_ping_ greift nur schreibend auf das serielle Device zu. 

## reset

Mit dem _reset_-Tool wird via Broadcast ein Reset aller CAN-Knoten veranlasst. 

Aufruf: 
    
    ./reset <device>
    

_reset_ greift nur schreibend auf das serielle Device zu. 

## qrybuf

Mit dem _qrybuf_-Tool fragt alle CAN-Knoten nach den Füllständen ihrer CAN-Buffer ab. 

Aufruf: 
    
    ./qrybuf <device>
    

_qrybuf_ greift nur schreibend auf das serielle Device zu. 

## qryerr

Mit dem _qryerr_-Tool fragt alle CAN-Knoten nach den CAN-Fehlerzählern ab. Es erfolgen pro CAN-Knoten drei Antwortmeldungen. 

Aufruf: 
    
    ./qryerr <device>
    

_qryerr_ greift nur schreibend auf das serielle Device zu. 

## setid

Mit dem _setid_-Tool wird die Controller-ID umprogrammiert. Dabei muss beim zu programmierenden Controller der ID-Taster gedrückt gehalten werden. Alle Controller, deren ID-Taster nicht gedrückt werden, antworten mit einem `SET_ID`/`MSG_ID_CHANGE_DISABLED`. Wenn der ID-Taster gedrückt wird, die neue ID aber der alten ID ist, bleibt die gespeicherte Konfiguration erhalten und der Controller antwortet mit `SET_ID`/`MSG_ID_NOT_CHANGED`. Wird die ID geändert, wird eine vorhandene Konfiguration gelöscht und der Controller antwortet mit `SET_ID`/`MSG_OK`. Danach wird ein Reset durchgeführt. 

Aufruf: 
    
    ./setid <device> <id>
    

_setid_ greift nur schreibend auf das serielle Device zu. 

## gwsim

_gwsim_ ist ein Tool, mit dem die [Stellwerks-Software](BedienungsAnleitung) getestet werden kann. Dazu müssen zwei Rechner mit einem Nullmodem-Kabel verbunden werden. Auf dem einem Rechner läuft die [Stellwerks-Software](BedienungsAnleitung), auf dem anderen läuft _gwsim_. _gwsim_ nimmt alle CAN-Frames entgegen und antwortet mit einem `MSG_OK`. Dadurch sollte die [Stellwerks-Software](BedienungsAnleitung) in einem fehlerfreiem Modus funktionieren. Die eingehenden und ausgehenden CAN-Frames werden auf der Konsole mitgeloggt. 

Aufruf: 
    
    ./gwsim <device>
    

_gwsim_ greift lesend und schreibend auf das serielle Device zu. 

## config

_config_ programmiert eine Testkonfiguration in den Controller mit der ID 2040. Dazu gehören zwei neue Weichen, zwei alte Weichen, vier Gleisabschnitte und ein Einfahrsignal kombiniert mit einem Vorsignal, ein Vorsignal und ein Gleissperrsignal verteilt an zwei Lichtsignalmodule. 

Folgende Konfiguration wird vorgesehen: 

Unitnumber|Typ|Bemerkung
----------|---|---------
2020|Weiche ohne Endabschaltung|Weichenmodul 
2021|Weiche ohne Endabschaltung|Weichenmodul 
2019|Weiche mit Endabschaltung|Weichenmodul 
2001|Weiche mit Endabschaltung|Weichenmodul 
100|Einfahrsignal|Lichtsignalmodul 3 
101|Vorsignal|Lichtsignalmodul 3 
102|Vorsignal|Lichtsignalmodul 2 
103|Gleissperrsignal|Lichtsignalmodul 2 
201|Gleisabschnitt|Gleismodul 
202|Gleisabschnitt|Gleismodul 
203|Gleisabschnitt|Gleismodul 
204|Gleisabschnitt|Gleismodul 

Aufruf: 
    
    ./config <device>
    

## switch

_switch_ testet die vier Weichen des Controllers mit der ID 2040. Diese werden zweimal jeweil nach links und nach rechts geschaltet. 

Aufruf: 
    
    ./switch <device>
    

## signal

_signal_ testet ein Einfahrsignal mit kombinierten Vorsignal am Controller mit der ID 2040. Alle Kombinationen werden rotierend und fortlaufend durchprobiert. Dazu gehört auch ein Testmuster (alle LEDs an) und alle LEDs aus. 

Aufruf: 
    
    ./signal <device>
    

## rail

_rail_ testet das Gleismodul am Controller mit der ID 2040. Alle vier angeschlossenen Gleisabschnitte werden zyklisch ein- und wieder ausgeschaltet. Dabei wird intern ein Zähler hochgezählt. Die ersten vier Bits repräsentieren jeweils einen Gleisabschnitt. So wird der erste Gleisabschnitt mit jedem Zyklus ein- und wieder ausgemacht, der zweite Abschnitt erst mit jedem zweiten, der dritte Abschnitt mit jedem vierten Zyklus, usw. Ein Zyklus dauert zwei Sekunden. 

Aufruf: 
    
    ./rail <device>
    

## occupation

_occupation_ fragt alle zwei Sekunden die Gleisbesetztanzeige eines Gleismoduls am Controller mit der ID 2040 ab. 

Aufruf: 
    
    ./occupation <device>
    

## send

Mit dem _send_-Tool können beliebige CAN-Frames gesendet werden. Es wird eine Ziel-ID übergeben, danach kommen beliebig viele Datenbytes. Die Datenbytes dürfen dezimal und hexadezimal angegeben werden. Hexadezimale Datenbytes müssen ein _0x_ vor dem Datenbyte haben. 

Aufruf: 
    
    ./send <device> <id> {bytes}
    

_send_ greift nur schreibend auf das serielle Device zu. 

## Logging-Ausgaben

Ausgehende Kommandos haben in etwa folgendes Ausgabe Format: 
    
    1215148970 # ID=0000:0000 len=1 stat=00 # PING # 0xbb >
    1215148971 # ID=0000:0000 len=1 stat=00 # PING # 0xbb >
    

Zeitstempel|ID &lt;Standard-ID&gt;:&lt;Extended-ID&gt;|len=&lt;Datenfeldlänge&gt;|stat=&lt;Status&gt;|Kommando &lt;ggf. weitere Datenbbytes&gt;|Prüfsumme der seriellen Übertragung|Richtung 

Bedeutung: 

Zeitstempel|Zeit der Sekunden seit dem 01.01.1970 
-----------|-------------------------------------
Standard-ID|Die 11-bittige CAN-Standard-ID, entspricht der Controller-ID 
Extended-ID|Der 16-bittige Anteil der CAN-Extended-ID, entspricht der Unitnumber 
Datenfeldlänge|Mindestens 1, da das Kommandobyte Pflicht ist. 
Status|0x00 bei Standard Data Frames, 0x40 bei Extended Data Frames 
Kommando|Das eigentliche Kommando. Dazu kommen ggf. ergänzende Datenbytes. 
Prüfsumme|Die Prüfsumme für die Übertragung über RS232 
Richtung|`>` steht für Senden, `<` steht für Empfangen 

Eingehende Antworten haben folgendes Format: 
    
    1215718180 # ID=07ff:0007 len=6 stat=51 # PING         MSG_OK               0007:0000 # 0x00  6632 <
    1215718181 # ID=07ff:0007 len=6 stat=51 # PING         MSG_OK               0007:0000 # 0x00  6633 <
    

Zeitstempel|ID=&lt;Std-ID&gt;:&lt;Ext-ID&gt;|len=&lt;Datenfeldlänge&gt;|stat=&lt;Status&gt;|Kommando|Antwort-Code|&lt;ggf. weitere Datenbbytes&gt;|Prüfsumme der seriellen Übertragung|lfd. Frame-Nummer|Richtung 

Bedeutung: 

Zeitstempel|Zeit der Sekunden seit dem 01.01.1970 
-----------|-------------------------------------
Standard-ID|Die 11-bittige CAN-Standard-ID, entspricht der Gateway-ID 0x7ff 
Extended-ID|Der 16-bittige Anteil der CAN-Extended-ID, der sendenden Controller-ID 
Datenfeldlänge|Mindestens 6, da das Kommandobyte, der Antwortcode, die Absende-ID (Controller-ID und Unitnumber) Pflicht ist. 
Status|0x00 bei Standard Data Frames, 0x20 bei Extended Data Frames, 0x40 steht für Empfang in Buffer 0, 0x80 in Buffer 1, die ersten drei Bits zeigen die Filterregel an, auf die das Frame passte 
Kommando|Das eigentliche Kommando 
Antwort-Code|Der Antwort-Code 
&lt;Standard-ID&gt;|Die Controller-ID des Absenders. 
&lt;Extended-ID&gt;|Die Unitnumber des Absenders 
weitere Datenbytes|Es ist noch Platz für zwei zusätzliche Bytes. 
Prüfsumme|Die Prüfsumme für die Übertragung über RS232 
Richtung|`>` steht für Senden, `<` steht für Empfangen 
