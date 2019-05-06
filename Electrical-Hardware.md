### Arduino and LED Wiring

<p align="center">
  <img src="https://user-images.githubusercontent.com/40870026/57202963-0eb15100-6f71-11e9-9339-5f8c124ce37f.PNG" width="600">
</p>

To achieve complete control of all of the LEDs within the LED rod, SKORE uses individually addressable LEDs with an Arduino micro-controller. Then, through serial communications between python and the Arduino, the SKORE application is able to control the LEDs.

### Printed Circuit Board

A printed circuit board (PCB) was designed to place the LEDs in a way that it would follow the height of the keys within the piano. Also, instead of having to solder wires between each LED and having to space out the LEDs perfectly, the PCB helps guide the assembly of the LEDs circuit and makes the manufacturing of the LED bar easier.

<p align="center">
  <img src="https://user-images.githubusercontent.com/40870026/57202967-183ab900-6f71-11e9-8c41-8cd5514cda67.PNG" width="500">
</p>

Once the PCB is created, the LEDs can be soldered onto the board. The LEDs only have three wires: 5V, data, and Ground. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/40870026/57202968-1ffa5d80-6f71-11e9-8339-bebdbc0a020e.PNG" width="500">
</p>