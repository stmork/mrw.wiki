# Pinbelegung der Lichtsignale

Es gibt mehrere Typen von Lichtsignalen, die jeweils ihr eigenes Konfigurationskommando haben. Es werden mindestens zwei und maximal fünf Pinnummern benötigt. Die Pinnummern können zwischen 0 und 63 inkl. sein. Pro Lichtsignal-Modul werden 16 Pins verbraucht. Es können demnach vier Lichtsignal-Module hintereinander geschaltet werden. Die Pins werden vom Ende (!) der Modulkette an gezählt. Die höchste Pinnummer ist somit dem CAN-Knoten am Nächsten. Wird nur ein Lichtsignal-Modul verbaut, so trägt es somit die Pins 48-63. Die Pins 0-47 sind unbelegt. Die Pinbelegung am Signalmodul lässt sich an Hand des folgenden Bildes ablesen: 

![Anschlüsse serielles Modul](https://github.com/stmork/mrw/blob/master/Bilder/Trac/PinBelegungLichtSignale/AnschluesseSerModul.jpg?format=raw)

Ein Signal muss vollständig an einem Modul untergebracht werden. Die Controller können zwar über die gesamten 64 Pins verteilt konfiguriert werden, allerdings lässt das die generierte Software nicht zu. Einige Lichtsignale haben mehrere gleichfarbige LEDs. Um diese Anschlüsse so zu markieren, dass es beim Anschluss an die Signalmodule nicht zu Verwechselungen kommt, sind diese Anschlüsse farblich markiert. Die ein `#`-Zeichen deutet auf die Markierung mit der angegebenen Farbe. 

## Vorsignal, 2-begriffig

Kommando|Pin A|Pin B
--------|-----|-----
`CFGPL2`|gelb lo, gelb lu|grün ro, grün ru 
    
    A           ---O O---     B
    
    
    A       ---O O---         B
    

## Vorsignal, 3-begriffig

Kommando|Pin A|Pin B|Pin C|Pin D
--------|-----|-----|-----|-----
`CFGPL3`|gelb lo|gelb lu|grün ro|grün ru
    
    A           ---O O---     C
    
    
    B blau #---O O---# gelb   D
    

## Blocksignal, 2-begriffig

Kommando|Pin A|Pin B
--------|-----|-----
`CFGML2`|rot|grün 
    
    
    
    
    
    A         ---O O---       B
    

## Einfahrsignal, 3-begriffig

Kommando|Pin A|Pin B|Pin C
--------|-----|-----|-----
`CFGML3`|rot|grün|gelb 
    
                   O---       B
    
    
    
    A         ---O O---       C
    

Bei einem einfachen Einfahrsignal ist die Farbkodierung eindeutig. Wird es mit einem Vorsignal kombiniert, müssen die Anschlüsse farbig markiert werden: 
    
                   O---# rot  B
    
    
    
    A         ---O O---# grün C
    ===========================
    A           ---O O---     C
    
    
    B blau #---O O---# gelb   D
    

## Ausfahrsignal, 4-begriffig

Kommando|Pin A|Pin B|Pin C|Pin D|Pin E
--------|-----|-----|-----|-----|-----
`CFGML4`|rot li|rot re|beide weißen|grün|gelb 
    
    D         ---O
    A         ---O O---# grün B
                   o---       C
    C         ---o
    E         ---O
    

Bei einem einfachen Ausfahrsignal ist die Farbkodierung eindeutig. Wird es
mit einem Vorsignal kombiniert, sollten die Anschlüsse farbig markiert
werden:
    
    D rot    #---O
    A         ---O O---# grün B
                   o---       C
    C         ---o
    E grün   #---O
    ===========================
    A           ---O O---     C
    
    
    B blau #---O O---# gelb   D
    

## Gleissperrsignal, 2-begriffig

Kommando|Pin A|Pin B
--------|-----|-----
`CFGSL2`|beide roten|beide weißen 
    
                   B
                   |
                   |
    A         ---O O O---     A
    B         ---O
