# Durchgangsprüfungen Signalmodul

** !!!Kurzschluss-Test!!! **

Drahtfarben: 

  * rot: 5V 
  * braun: 12V 
  * grau: GND 
  * gelb: Data 

## Durchgangsprüfung gegen Masse

### Ser In

  * 1, 2 

### Set out

  * 1, 2 

### 74HC585 A und B

  * 8, 13 

### ULN 2803 A und B

  * 9 

## Durchgangsprüfung gegen 5V

### Ser In

  * 9, 10 

### Set out

  * 9, 10 

### 74HC585 A und B

  * 10, 16 

## Durchgangsprüfung gegen 12V

### Ser In

  * 4, 6, 8 

### Ser out

  * 4, 6, 8 

### ULN 2803 A und B

  * 10 

## Datenleitungen

### Ser In

  * 3 -&gt; 74HC585 A 12 -&gt; 74HC585 B 12 
  * 5 -&gt; 74HC585 A 11 -&gt; 74HC585 B 11 
  * 7 -&gt; 74HC585 A 14 

### Ser out

  * 3 -&gt; 74HC585 A 12 -&gt; 74HC585 B 12 
  * 5 -&gt; 74HC585 A 11 -&gt; 74HC585 B 11 
  * 7 -&gt; 74HC585 B 9 

### 74HC585 A

  * 1 -&gt; ULN A 7 
  * 2 -&gt; ULN A 6 
  * 3 -&gt; ULN A 5 
  * 4 -&gt; ULN A 4 
  * 5 -&gt; ULN A 3 
  * 6 -&gt; ULN A 2 
  * 7 -&gt; ULN A 1 
  * 8 -&gt; Ser In 1, 2 -&gt; Ser Out 1, 2 (Masse) 
  * 9 -&gt; 74HC585 B 14 
  * 10 -&gt; Ser In 9, 10 -&gt; Ser Out 9, 10 (+5V) 
  * 11 -&gt; Ser In 5 -&gt; Ser Out 5 -&gt; 74HC585 B 11 
  * 12 -&gt; Ser In 3 -&gt; Ser Out 3 -&gt; 74HC585 B 12 
  * 13 -&gt; Ser In 1, 2 -&gt; Ser Out 1, 2 (Masse) 
  * 14 -&gt; Ser In 7 
  * 15 -&gt; ULN A 8 
  * 16 -&gt; Ser In 9, 10 -&gt; Ser Out 9, 10 (+5V) 

### 74HC585 B

  * 1 -&gt; ULN B 7 
  * 2 -&gt; ULN B 6 
  * 3 -&gt; ULN B 5 
  * 4 -&gt; ULN B 4 
  * 5 -&gt; ULN B 3 
  * 6 -&gt; ULN B 2 
  * 7 -&gt; ULN B 1 
  * 8 -&gt; Ser In 1, 2 -&gt; Ser Out 1, 2 (Masse) 
  * 9 -&gt; Ser Out 7 
  * 10 -&gt; Ser In 9, 10 -&gt; Ser Out 9, 10 (+5V) 
  * 11 -&gt; Ser In 5 -&gt; Ser Out 5 -&gt; 74HC585 A 11 
  * 12 -&gt; Ser In 3 -&gt; Ser Out 3 -&gt; 74HC585 A 12 
  * 13 -&gt; Ser In 1, 2 -&gt; Ser Out 1, 2 (Masse) 
  * 14 -&gt; 74HC585 A 9 
  * 15 -&gt; ULN A 8 
  * 16 -&gt; Ser In 9, 10 -&gt; Ser Out 9, 10 (+5V) 
