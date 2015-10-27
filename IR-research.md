# IR and Laser Research  

##IR Communication 
The Mystic Puzzle requirements state that it must be able to transmit health, damage, and stun packets. It does not need to receive any transmissions. There are also no requirements with specific details in regards to how to transmit the IR signals. Because of this, the IR part of this project is fairly simple. The Mystic Puzzle will contain one IR emitter at the front of the box to send a signal towards the person trying to complete the game. The three different signals will be IRAttack, IRHeal, and IRStun. It will be driven using an IR led driver circuit with the control signal coming from the PWM output on the microcontroller. A flowchart of the IR transmit can be seen below in Figure 1.  

An example of IRAttack  

High 10 Cycles > Low 140 Cycles > High 20 Cycles > Low 130 Cycles > High 20 Cycles > Low 130 Cycles > High 150 Cycles. Total 600 cycles  

An example of IRHeal  

High 10 Cycles > Low 140 Cycles > High 30 Cycles > Low 120 Cycles > High 30 Cycles > Low 120 Cycles > High 150 Cycles. Total 600 Cycles  

An example of IRStun  

High 10 Cycles > Low 140 Cycles > High 40 Cycles > Low 110 Cycles > High 40 Cycles > Low 110 Cycles > High 150 Cycles  

Each of the IR emitters in Table 1 fit the requirements needed for the Mystic Puzzle. My first and second choice are pretty similar to each other and both will work equally well. The VSMB3940X01-GS08 will most likely be the chosen emitter given that it has a higher intensity and only costs 20 cents more.   

IR Emitter Products
[research]http://i.imgur.com/BqyRsjk.png)  
