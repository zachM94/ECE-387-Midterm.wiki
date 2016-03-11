--Zachary McQuigg

With many portable devices comes the need for removable data storage. This is where SD cards come in handy. These small memory devices are capable of holding multiple gigabytes of data. Due to this, they are used in devices such as smart phones, cameras, ebooks, and more. When working with embedded systems SD cards can be used for data logging, storing video data, graphics data, and so on. 

# **WHAT I DID**

For the midterm project I used an SD card reader, a liquid crystal display (LCD), and three buttons to show how it is possible to write data to and read data from an SD card using an Arduino Uno microcontroller. This device can be seen below:

![](https://raw.githubusercontent.com/wiki/zachM94/ECE-387-Midterm/20160308_173127.jpg) 

When the device is initially turned on, it checks to make sure the SD card is inserted and working properly. If this is the case, then the LCD screen prints "SD Ready", but if something is wrong, it will print "SD Failed". Once the LCD screen prints the ready message, the device is good to go. The button on the far right writes to a file called "count.txt". If this file is not already present on the SD card, then it will be created. Each time this button is pressed a counter is increased by one and its value at that time is written to count.txt. With each press of the button the LCD screen also displays "Writing to File", along with the value of the counter. In order to prove that the data was actually written to the SD card, I set up the button on the far left. When this button is pressed, count.txt is scanned and printed to the Arduino serial monitor. The LCD screen will also display "File printed to serial monitor" when this button is pressed. The middle button (located toward the right of the breadboard) was added in order to show how simple it is to remove unwanted data. Therefore, when this button is pressed, count.txt is erased from the SD card and the counter is reset. At this time the LCD screen will also display "File Erased". This can all be seen by watching the demo video:

[Midterm Demo](https://youtu.be/TKEj8kZn7Cg)

# **WIRING THE EMBEDDED SYSTEM**

The wiring on the above image is hard to follow. Due to this, I created a diagram that gives a much better representation of how to wire this device. This diagram can be seen below:

![](https://raw.githubusercontent.com/wiki/zachM94/ECE-387-Midterm/ECE%20387%20Midterm%20Diagram.jpg)

The SD card reader is known as a Serial Peripheral Interface (SPI) device. SPI makes it possible for the master device (the microcontroller) to communicate with the slave (SD card reader). This is done using pins 11, 12, and 13 on the Arduino uno. Pin 11 acts as the Master Out Slave In (MOSI), pin 12 acts as the Master In Slave Out (MISO), and pin 13 acts as the serial clock (SCK). Along with these pins is a fourth pin, which is used to enable and disable the SD card. This is labeled as CS on the SD card reader and usually maps to the SS pin (pin 10 on Arduino Uno), but any pin can be used. The chip that I used has eight pins, however, only six of them are required. The reason for this is the SD card reader supports both, 5V and 3.3V input. For the purpose of this project I used a 5V input. To better show the pin placements of the chip, I took a picture and labeled where each pin should map to on the Arduino Uno. This can be seen below:

![](https://raw.githubusercontent.com/wiki/zachM94/ECE-387-Midterm/SD_Reader.jpg)

Along with this chip I also used the 16x2 LCD screen. The wiring for this can easily be found on the Arduino website ([Image of Wiring](https://www.arduino.cc/en/uploads/Tutorial/LCD_Base_bb_Fritz.png)). When setting this up I used six digital I/O pins. The pins I used can be seen in the project diagram above, however, any of the digital pins can be used as long as it is made clear when programming the chip. I also attached a 10k potentiometer to the LCD screen. Its only function is to dim or brighten the LCD screen text.

# **THE PROGRAMMING**

The code that I wrote out for my embedded system can be found within the "Code" tab of this repository. While programming this device I took advantage of three libraries: SD.h, SPI.h, and LiquidCrystal.h. Each of these libraries contain functions that make the programming of this devise a much less stressful venture. Along with these libraries I also referenced a series of example codes provided by Arduino in order to get a better understanding of how to program the chips. Below I provide a link to the Arduino page explaining the various functions that each library provides:

[SD Library](https://www.arduino.cc/en/Reference/SD)  
[Liquid Crystal Library](https://www.arduino.cc/en/Reference/LiquidCrystal)  
[SPI Library](https://www.arduino.cc/en/Reference/SPI)

For the purposes of this project I took advantage of the following functions:

SD Library:

`begin()`     : Initializes the SD card and the library  
`open()`      : Opens, or creates a file on the SD card  
`close()`     : Closes a file on the SD card  
`remove()`    : Removes a file from the SD card  
`available()` : Checks if bytes are available for reading from a file on the SD card

Liquid Crystal Library: 

`LiquidCrystal()` : Create a variable of type LiquidCrystal and maps the pins to the Arduino  
`begin()`         : Initializes the LCD screen and specifies its width and height  
`print()`         : Prints text to the LCD screen  
`setCursor()`     : Sets the cursor to a designated location on the LCD screen  
`clear()`         : Clears all text from the LCD screen and places cursor in the upper left corner

# **Knowledge Gained**

By completing this project I got a much better understanding of how an SD card can be used within embedded systems. Learning how to read and write to an SD card could be essential to some projects. The reason I chose this chip for my midterm was because I needed to learn how to use it for the group project. My group and I will be using the SD card reader to help load video data to the SD card. I found that even a small project like this can be a chore to figure out. However, it is very beneficial for me to have learned it. Aside from the SD card reader, the midterm also gave me a reason to learn about liquid crystal displays and how to control them using a microcontroller. All in all, this project was very interesting and worth my while. I believe by figuring this out now, the group project will be made easier, however, I still expect my group to hit many road blocks on the path to completing our more advanced embedded system. 

# **References**

"Arduino SD Card Example." _Getmicros.net_. Web. 28 Feb. 2016.  
<http://www.getmicros.net/arduino-sd-card-example.php>

""Hello World!"" _Arduino.cc_. Web. 07 Mar. 2016.  
<https://www.arduino.cc/en/Tutorial/HelloWorld>

"How To Use SD Card with Arduino." _Oscarliang.net_. 26 Jan. 2014. Web. 26 Feb. 2016.  
<http://blog.oscarliang.net/sd-card-arduino/>

"LiquidCrystal Library." _Arduino.cc_. Web. 07 Mar. 2016.  
<https://www.arduino.cc/en/Reference/LiquidCrystal>

"SD Library." _Arduino.cc_. Web. 26 Feb. 2016.  
<https://www.arduino.cc/en/Reference/SD>