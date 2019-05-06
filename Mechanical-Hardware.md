
<p align="center">
  <img src="https://user-images.githubusercontent.com/40870026/57202752-aeb9ab00-6f6e-11e9-8bf2-cd6be547b564.PNG" width="600">
</p>

The mechanical hardware of SKORE is composed of an LED bar, consisting of octave segments and an Arduino micro-controller. The octave segments are placed above the keyboard, with LEDs designated to a different key. With these LEDs and the Arduino, synchronization between the music sheet displayed in the SKORE application and the LED Bar can be achieved. This informs the user of what note(s) they need to play to follow the music sheet.

# Piano Breakdown

<p align="center">
  <img src="https://user-images.githubusercontent.com/40870026/57202446-fc341900-6f6a-11e9-85ce-7b0f52dbd66d.png" width="300"> <img src="https://user-images.githubusercontent.com/40870026/57202445-f63e3800-6f6a-11e9-9052-c0224af3795a.png" width="300">
</p>

The goal of SKORE is to create a modular device that can work with different pianos, of different sizes and designs. This was achieved by making the LED bar modular and segmented by octaves. Due to key size differences between the most common piano sizes (61, 76, and 88), only a 76 and an 88 LED bar models were designed. 

Overall, the LED bar can be broken down into three sections: beginning, middle, and end. The beginning and end pieces for both 76 and 88 are different; however, the 5 middle octaves are similar enough to be implemented with a single design. 

### Middle Segment Case

<p align="center">
  <img src="https://user-images.githubusercontent.com/40870026/57202453-14a43380-6f6b-11e9-86f6-a4b13d4351f1.png" width="500">
</p>

The middle segment case is the base model for the entire LED bar. The middle segment case is composed of a front, back, and base. 

### Beginning/End Segment Case

The segments at the extremities of the LED bar are catered to the specific side and piano size. However, they are roughly the same design as that of the middle segment case.

### Arduino Case

<p align="center">
  <img src="https://user-images.githubusercontent.com/40870026/57202456-21288c00-6f6b-11e9-9b64-b26418d9d2f2.png" width="300">
  <img src="https://user-images.githubusercontent.com/40870026/57202460-25ed4000-6f6b-11e9-85c9-d08248077a74.png" width="300">
</p>

The Arduino case houses the Arduino, a troubleshooting LED, and the external cables to connect the Arduino to a PC and the LED rod. A lid on top provides a simple way of accessing the Arduino during code troubleshooting.
