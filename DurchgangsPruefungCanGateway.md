# Durchgangsprüfungen CAN-Gateway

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
  * 5 (Jumper!) 
  * 9 

### PCA82C250

  * 2 

### SPI-Stecker

  * 4, 6, 8, 10 

## JTAG-Stecker

  * 2, 10 

## Durchgangsprüfung 5V

### ATmega32

  * 10 
  * 30 

### MCP2515

  * 18 

### PCA82C250

  * 3 

### SPI-Stecker

  * 2 

## JTAG-Stecker

  * 4, 7 

## Datenleitung

### ATmega32

  * 3 -&gt; MCP 12 
  * 5 -&gt; MCP 16 
  * 6 -&gt; MCP 14 -&gt; ISP 1 
  * 7 -&gt; MCP 15 -&gt; ISP 9 
  * 8 -&gt; MCP 13 -&gt; ISP 7 
  * 9 -&gt; ISP 5 
  * 24 -&gt; JTAG 1 
  * 25 -&gt; JTAG 5 
  * 26 -&gt; JTAG 3 
  * 27 -&gt; JTAG 9 

### MCP 2515

  * 1 -&gt; PCA 1 
  * 2 -&gt; PCA 4 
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
