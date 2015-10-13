#Micro-controller Research

###PIC
####PIC requirements:
#####Hardware:
1.	Enough Pins  
2.	SPI  
3.	I2C
4.	At least two pin interrupts   
5.	Interface with the laser detector (GPIO)  

![(Block)](http://i.imgur.com/fdIOWEh.png)  

![(Block)](http://i.imgur.com/Q3HgvIF.png)  

####Reasons:

First choice: PIC24HJ128GP502  
![(Block)](http://i.imgur.com/SBB9i9J.png)  

####HARDWARE
3 RPs left and 2 bidirectional port I/O left, which makes it have the enough pins for the project without too much waste and have some back up pins just in case. For this project, we only need one SPI, one I2C, one UART, which provides a lot of options. Using the remappable pins can makes the whole project more flexible for example the PCB layout can be relatively easier.
#####SOFTWARE
1.	16 bit family is more powerful than 8 bit and in terms of programming there are more resources related to it.
2.	We can easily upgrade or modify the code to the same family chips.  

####Pinouts
![(Block)](http://i.imgur.com/1M46lXO.png)  

###OLED


#####Requirements:
1.	Good Dimension to fit into the Puzzle platform to look nice.
2.	Relatively acceptable price.
3.	Interface with PIC
4.	Graphical Display.
5.	Can be delivered within the prototyping phase.
#####Bonus:
1.	Existing Library for the driver.
2.	Existing resources online.
3.	Breakout Board Available.

![(Block)](http://i.imgur.com/8sLOyWJ.png)  

My first choice is NHD-3.12-25664UCB2 from the Newhaven Display.  

![(Block)](http://i.imgur.com/si2Rhjm.jpg)  

1.	It fit in the LED ring and is a decent size to display the visual part.
2.	The pixel is the highest which means better display quality
3.	It is cheapest one
4.	SPI interface saves a lot of pins
5.	OLED itself display better than LCD due to the technology difference (Brightness, color space, viewing angle, size and so on)
6.	NHD series from Newhaven can deliver the OLED in 2 days, while DS-G160128STBWW is from China, which takes a lot of time for shipping.
7.	No currently SSD1322 library found, might need to write own driver.


####OLED Specifications
3.12’’ diagonal size
256 x 64 pixel resolution
Emitting Color: Blue
+2.95V power supply

####Function and Features
• 256 x 64 pixel resolution
• Built‐in SSD1322 controller
• Parallel or serial MPU interface
• Single, low voltage power supply
• RoHS compliant

