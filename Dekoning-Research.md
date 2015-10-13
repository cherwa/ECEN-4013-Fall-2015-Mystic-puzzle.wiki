#Motor Control and Packaging Research
###Option 1.  
####Block Diagram – Motor control  

![(Block)](http://i.imgur.com/kbRxjY8.png)

#####Pseudo Code for PCA9685 Control  
Start SCLK oscillating  
Lower SDA  
Send address of PCA9685 - PCA9685 LED All Call address (1110 000) Last bit determines r/w  
//communication begun!  
//Set up the 50 Hz oscillation  
Next Send control Register - look up in table 7.3  
Set mode to sleep,  
Set Prescale to 25MHz /(4096*50)   -1  
Set mode to 00010001 so prescale takes effect  
Set mode to xa0  
//Set all servos to 5% duty cycle, no delay  
//Set a servo to "lowered" position  
set LED_ON_H and LED_ON_L to 0  
Set LED_OFF_L to FLOOR(0.05*4096),  
and LED_OFF_H to FLOOR(0.05*4096)>>8  
//Set a servo to "raised" position  
set LED_ON_H and LED_ON_L to 0  
Set LED_OFF_L to FLOOR(0.1*4096),  
and LED_OFF_H to FLOOR(0.1*4096)>>8  
//end communication  
Raise both lines  

 
#####Frames and Guide Boxes  
![(Block)](http://i.imgur.com/RxbNe6Y.png)
 
 

#####Packaging design  

![(Block)](http://i.imgur.com/yqMlMWt.png)
 
NOTE: the middle two layers are replaced with the “Guide Boxes”  
Raised Top is on a hinge, back inch of the box is a passage for wires, all the way up to the lid. The back of the   lid will house the timer display and a circle of indicator lights.  
By layer from top: 1.5” lid, 5” obstacle layer, 11” servo and frame layer, 3” circuit layer.     
 
#####Top Down View of the Packaging  
![(Block)](http://i.imgur.com/FWTuit4.png)
 
#####Game Plan  
![(Block)](http://i.imgur.com/SvAgb2a.png)

#####Packaging Material   
Wood – cut plywood sheets to the correct dimensions and assemble  
3D print frames and pieces (slide pre-cut mirrors into the 4 mirror pieces, adjust as needed)  



 

###Alternative Approaches   

![(Block)](http://i.imgur.com/UW5J4ia.png)  

Use PWM to control the CLK input and deliver the correct duty cycles to each servo  
Cons: messy time distribution  
 
#####Initial packaging plan  
![(Block)](http://i.imgur.com/O7sMFP2.png)  
 
#####Game Plan  

![(Block)](http://i.imgur.com/rx8xc2J.png)  

Packaging Material  
3D print it all!  

 
