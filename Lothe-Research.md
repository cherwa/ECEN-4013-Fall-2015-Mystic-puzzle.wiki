#Research
##IR Communication 
The Mystic Puzzle requirements state that it must be able to transmit health, damage, and stun packets. It does not need to receive any transmissions. There are also no requirements with specific details in regards to how to transmit the IR signals. Because of this, the IR part of this project is fairly simple. The Mystic Puzzle will contain one IR emitter at the front of the box to send a signal towards the person trying to complete the game. The three different signals will be IRAttack, IRHeal, and IRStun. It will be driven using an IR led driver circuit with the control signal coming from the PWM output on the microcontroller. A flowchart of the IR transmit can be seen below in Figure 1.  

An example of IRAttack  

High 10 Cycles > Low 140 Cycles > High 20 Cycles > Low 130 Cycles > High 20 Cycles > Low 130 Cycles > High 150 Cycles. Total 600 cycles  

An example of IRHeal  

High 10 Cycles > Low 140 Cycles > High 30 Cycles > Low 120 Cycles > High 30 Cycles > Low 120 Cycles > High 150 Cycles. Total 600 Cycles  

An example of IRStun  

High 10 Cycles > Low 140 Cycles > High 40 Cycles > Low 110 Cycles > High 40 Cycles > Low 110 Cycles > High 150 Cycles  

Each of the IR emitters in Table 1 fit the requirements needed for the Mystic Puzzle. My first and second choice are pretty similar to each other and both will work equally well. The VSMB3940X01-GS08 will most likely be the chosen emitter given that it has a higher intensity and only costs 20 cents more.   

###IR Emitter Products  
![(research)](http://i.imgur.com/BqyRsjk.png)  

##Laser Control
For the laser control section of the project, the task is to appropriately select the right laser and to set up a laser detection circuit. In order to choose the correct laser, a lot of different things were taken into consideration. The laser has to be strong enough in order to trigger the detection circuit in light but not strong enough to be a hazard. The class 2 laser is a good fit considering it will have enough power and is also considered safe. A class 2 laser is eye safe for unintentional exposures after about 2 ft. It is also considered safe because of the blink reflex. A class 3R laser can also be used if handled correctly. The wavelength of the laser will be 650 nm which produces a red dot. This wavelength was chosen because it is generally cheaper than green and it has a better power requirement. For this project, the laser will run from 1-5mW. Some basic laser safety information can be seen in Figure 3 and Figure 4. 

![(research)](http://i.imgur.com/kA74skj.png)  
Source:
[Laser](http://www.amazon.com/Farhop-650nm-Laser-Diode-Module/dp/B00VCR036Q/ref=sr_1_1?s=electronics&ie=UTF8&qid=1445967975&sr=1-1&keywords=3+volt+laser)  


###Laser Safety
![(research)](http://i.imgur.com/IgQlYZk.png)  
Source:
[Laser Safety](laserpointersafety.com)  

![(research)](http://i.imgur.com/4XMq1DH.png)  


###Laser Detection
In order to detect if the laser has reached its destination, a photo-detector circuit will be used. This can be done using a comparator circuit. A comparator compares two voltages and outputs a digital signal indicating which is larger. This will be used to determine if the laser has reached its destination to the photo resistor. I am going to use the LM993 for my comparator. It has two inbuilt comparators and should be perfectly capable for this use. A laser detection comparator circuit can be seen below in Figure 6. This circuit uses a phototransistor, however, I am choosing to use a photo resistor. This circuit will be pretty similar. In this non-inverting design, the output is low when the sensor is dark. The output will go high once the laser hits the photo resistor. Some of the resistor values below will need to be changed and tested in the prototyping phase.   

![(research)](http://i.imgur.com/NC1gqc5.png)  
Source:  
[Laser Safety](https://www.cogeco.ca/web/on/en/my_cogeco/)  

###Button
The button will be done mostly in software. The laser will be turned off and when the button is pressed it will turn on for a couple seconds. This will be done using an if-statement as well as a delay.  

A second alternative to this option will be using a glass cover on top of the box that protects the user from the laser. It would allow us to use a more powerful laser and the glass cover on top could be used as the button to allow the laser to turn on. This option is a little more complicated which is why we decided to go with a lower power laser and a button.   

