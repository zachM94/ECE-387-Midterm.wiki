With many portable devices comes the need for removable data storage. This is where SD cards come in handy. These small memory devices are capable of holding multiple gigabytes of data. Due to this, they are used in devices such as smart phones, cameras, ebooks, and more. When working with embedded systems SD cards can be used for data logging, storing video data, graphics data, and so on. 

# **WHAT I DID**

For the midterm project I used an SD card reader, a liquid crystal display (LCD), and three buttons to show how it is possible to write data to and read data from an SD card using and Arduino Uno microcontroller. This device can be seen below:

![](https://raw.githubusercontent.com/wiki/zachM94/ECE-387-Midterm/20160308_173127.jpg) 

When the device is initially turned on, it checks to make sure the SD card is inserted and working properly. If this is the case, then the LCD screen prints "SD Ready", but if something is wrong it will print "SD Failed". Once the LCD screen prints the ready message, the device is good to go. The button on the far right writes to a file called "count.txt". If this file is not already present on the SD card, then it will be created. Each time this button is pressed a counter is increased by one and its value at that time is written to count.txt. With each press of the button the LCD screen also displays "Writing to File", along with the value of the counter. In order to prove that the data was actually written to the SD card, I set up the button on the far left. When this button is pressed, count.txt is scanned and printed to the Arduino serial monitor. The LCD screen will also display "File printed to serial monitor" when this button is pressed. The middle button (located toward the right of the breadboard) was added in order to show how simple it is to remove unwanted data. Therefore, when this button is pressed, count.txt is erased from the SD card and the counter is reset. At this time the LCD screen will also display "File Erased". This can all be seen by watching the demo video:

[Midterm Demo](https://youtu.be/TKEj8kZn7Cg)

# **WIRING THE EMBEDDED SYSTEM**

The wiring on the above image is hard to follow. Due to this, I created a diagram that gives a much better representation on how to wire this device. This diagram can be seen below:

![](https://raw.githubusercontent.com/wiki/zachM94/ECE-387-Midterm/ECE%20387%20Midterm%20Diagram.jpg)

The SD card reader is known as a Serial Peripheral Interface (SPI) device. SPI makes it possible for the master device (the microcontroller) to communicate with the slave (SD card reader). This is done using pins 11, 12, and 13 on the Arduino uno. Pin 11 acts as the Master Out Slave In (MOSI), pin 12 acts as the Master In Slave Out (MISO), and pin 13 acts as the serial clock (SCK). Along with these pins is a fourth pin, which is used to enable and disable the SD card. This is labeled as CS on the SD card reader and usually maps to the SS pin (pin 10 on Arduino Uno), but any pin can be used. The chip that I used has eight pins, however, only 6 of them are required. The reason for this is the SD card reader supports both, 5V and 3.3V input. For the purpose of this project I used a 5V input. To better show the pin placements of the chip, I took a picture and labeled where each pin should map to on the Arduino Uno. This can be seen below:

![](https://raw.githubusercontent.com/wiki/zachM94/ECE-387-Midterm/SD_Reader.jpg)

Along with this chip I also used the 16x2 LCD screen. The wiring for this can easily be found on the Arduino website ([Image of Wiring](https://www.arduino.cc/en/uploads/Tutorial/LCD_Base_bb_Fritz.png)). When setting this up I used six digital I/O pins. The pins I used can be seen in the project diagram above, however, any of the digital pins can be used as long as it is made clear when programming the chip. I also attached a 10k potentiometer to the LCD screen. Its only function is to dim or brighten the LCD screen text.

# **THE PROGRAMMING**

While programming this device I took advantage of three libraries: SD.h, SPI.h, and LiquidCrystal.h. 