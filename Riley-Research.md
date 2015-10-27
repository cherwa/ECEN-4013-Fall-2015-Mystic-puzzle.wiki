#Power System Research  

##### Power Needs
![(Block)](http://i.imgur.com/ThWfQQk.png)

![(Block)](http://i.imgur.com/ccVtp2q.png)

For the power supply, it was decided to go with a 5v, 12 amp supply that is plugged into a wall outlet. The second option is going with a 5v, 15 amp supply. This is way more current than the project needs.  

5 volt, 10 amp power supply:  
![(research)](http://i.imgur.com/l4lNQAd.png)  
Source:  
[10 amp supply](http://www.circuitspecialists.com/power-supply-5-volts-12-amps.html)  
Datasheet:  
[10 amp supply](http://www.circuitspecialists.com/content/58312/PS1-60W-SL.pdf)

![(Block)](http://i.imgur.com/WZ5M9u2.png)

For the the regulators, there were two types looked at to meet the requirements. These two are a buck regulator and a linear regulator. The buck regulator is more efficient than a linear regulator and is better at higher current. The linear regulator on the other hand is better for lower current voltage regulation.  

For option 1, it was chosen to go with a linear fixed 3v regulator due to the current needed being small and a fixed 3.3 volt buck regulator for the larger current needs. For the back up, a 1.23V-37V buck regulator that could serve both of the other options.  

3.3 volt regulator:  
![(research)](http://i.imgur.com/IHsOB4c.png)  
Source:  
[3.3 volt regulator](http://www.mouser.com/Search/ProductDetail.aspx?R=LM2675N-3.3%2fNOPBvirtualkey59500000virtualkey926-LM2675N-33%2fNOPB)  
Datasheet:  
[3.3 volt regulator](http://www.mouser.com/ds/2/405/lm2675-453002.pdf)
