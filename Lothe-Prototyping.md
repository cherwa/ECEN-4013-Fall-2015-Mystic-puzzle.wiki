#IR and Laser Prototyping

##IR and Detection Boards

####Ir Transmit Board
![(proto)](http://i.imgur.com/LCf4u9n.jpg)  

####Photo Detection board
![(proto)](http://i.imgur.com/J0n5OqG.jpg)  

##IR communication
![(proto)](http://i.imgur.com/iFGWHH8.png)  

A 56Khz signal with a duty cycle of 50% was first created from the PIC using Output Compare.  
![(proto)](http://i.imgur.com/Mh6QNpe.png)  

###IR Attack  
High 10 Cycles > Low 140 Cycles > High 20 Cycles > Low 130 Cycles > High 20 Cycles > Low 130 Cycles > High 150 Cycles. Total 600 cycles   
![(proto)](http://i.imgur.com/6E0gPfR.png)   

###IRHeal

High 10 Cycles > Low 140 Cycles > High 30 Cycles > Low 120 Cycles > High 30 Cycles > Low 120 Cycles > High 150 Cycles. Total 600 Cycles   
![(proto)](http://i.imgur.com/BG04Eea.png)   

###IRStun

High 10 Cycles > Low 140 Cycles > High 40 Cycles > Low 110 Cycles > High 40 Cycles > Low 110 Cycles > High 150 Cycles   
![(proto)](http://i.imgur.com/OJgIbkx.png)    

###Circuit
![(proto)](http://i.imgur.com/KHqmcMJ.png)  

###Laser Control  
![(proto)](http://i.imgur.com/ZVcpd0a.png)   

I used a led in the prototype circuit in order to show how it works. The lm393 produces an open collector output which is used to turn off the led. The output of the circuit is a 1 when the laser hits the photo resistor and a 0 when it doesn’t.   

![(proto)](http://i.imgur.com/mp8hTRH.png)   

###Button
![(proto)](http://i.imgur.com/AAofqYw.png)   







