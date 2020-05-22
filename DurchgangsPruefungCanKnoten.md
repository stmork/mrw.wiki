# Durchgangsprüfungen CAN-Knoten

** !!!Kurzschluss-Test!!! **

Drahtfarben: 

  * rot: 5V 
  * braun: 12V 
  * grau: GND 
  * gelb: Data 

## Durchgangsprüfung gegen Masse

### ATmega32

  * 11 
  * 31 

### MCP2515

  * 4 (Jumper!) 
  * 5 (Taster!) 
  * 6 
  * 9 

### PCA82C250

  * 2 

### Port-Stecker

  * 5, 7, 9 

### SPI-Stecker

  * 4, 6, 8, 10 

### Ser-Stecker

  * 1, 2 

## Durchgangsprüfung 5V

### ATmega32

  * 10 
  * 30 
  * 32 

### MCP2515

  * 18 

### PCA82C250

  * 3 

### Port-Stecker

  * 1, 3 

### SPI-Stecker

  * 2 

### Ser-Stecker

  * 9, 10 

## Durchgangsprüfung 12V

### Port-Stecker

  * 11, 13, 15 

### Ser-Stecker

  * 4, 6, 8, 

## Datenleitung

### ATmega32

  * 1 -&gt; Ser 7 
  * 2 -&gt; Ser 5 
  * 3 -&gt; MCP 12 
  * 4 -&gt; Ser 3 
  * 5 -&gt; MCP 16 
  * 6 -&gt; MCP 14 -&gt; ISP 1 
  * 7 -&gt; MCP 15 -&gt; ISP 9 
  * 8 -&gt; MCP 13 -&gt; ISP 7 
  * 9 -&gt; ISP 5 
  * 13 -&gt; MCP 3 (Jumper!) 

### MCP 2515

  * 1 -&gt; PCA 1 
  * 2 -&gt; PCA 4 
  * 3 -&gt; ATmega 13 (Jumper!) 
  * 12 -&gt; ATmega 3 
  * 13 -&gt; ATmega 8 -&gt; ISP 7 
  * 14 -&gt; ATmega 6 -&gt; ISP 1 
  * 15 -&gt; ATmega 7 -&gt; ISP 9 
  * 16 -&gt; ATmega 5 

## PCA82C250

  * 1 -&gt; MCP 1 
  * 4 -&gt; MCP 2 
  * 6 -&gt; CAN-L 
  * 7 -&gt; CAN-H 
