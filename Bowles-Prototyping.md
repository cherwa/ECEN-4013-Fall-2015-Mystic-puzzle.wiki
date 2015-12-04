#Audio and Visual Prototyping
The LED rings are comprised of 60 WS2812. The major issue was with the timing of the 1 and 0 periods. The 0 sequence chart was on for 0.2-0.4 micro seconds, and off for 0.65-0.95 micro seconds. The 1 sequence chart was on for 0.55-0.85 micro seconds, and off for 0.45-0.75 seconds. The method we used to achieve this was bit banging, but the speed of the PIC (24HJ128GP502) was too slow. After talking to Cherwa and with help from group member we finally got the correct timing after speeding the PIC up to 16Mhz.
 
The audio for the project uses 4D’s Sound Module –II, an 20 watt amplifier and 2 4 inch diameter speakers. The Sound Module uses Universal Asynchronous Receiver/Transmitter (UART). The baud rate which is uses is 9600. The device was transmitting data that could be picked up with the oscilloscope but the Sound Module was not recognizing the data. Once setting the PIC successfully to the correct baud rate with help the sound module was able to receive data and play audio.  

###Audio Code  



###LED Ring Code  
