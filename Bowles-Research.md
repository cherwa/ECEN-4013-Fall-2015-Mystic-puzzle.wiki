#Audio and Visual Research
###Audio  
1st choice; 4D-SoMo-II (http://www.4dsystems.com.au/product/SOMO_II/)  
2nd choice; FX Mini Sound Board (https://www.adafruit.com/products/2341)  

|                | Interface Type | Power Usage          | Audio Format  |
| -------------  | -------------  | -------------------- | ------------- |
| 1st Choice     | 2-Wire UART    | 3.3-5V, 20mA-200mA   | .mp3          |
| Second Choice  | 2-Wire UART    | 3.3-5.5V, 20mA-200mA | .OGG          |

Each was about the same price. I picked the first choice because it looks like it would be easier to configure, it also accepted a 16G micro-SD card which would be able to hold more sounds. Another reason was that the first choice used a familiar audio format (.mp3).  

###Audio Amplifier
1st choice; Stereo 20W Class D Audio Amp (https://www.adafruit.com/products/1752)  
2nd choice; Stereo 3.7W Class D Audio Amp (https://www.adafruit.com/products/987)  

|                | output                | Power Usage          | Max Gain      |
| -------------  | --------------------- | -------------------- | ------------- |
| 1st Choice     | 20W, 4Ω, THD+N 10%    | 2.7-5V, 20mA-200mA   | 29.5dB        |
| Second Choice  | 3.7W, 3Ω, THD 10%     | 2.7-5.5V, 20mA-200mA | 18 dB         |


I picked the first choice because it would be able to drive a bigger speaker and produce a better sound. The first board is 20Watt compared to 3.7Watt. 


###Speakers
1st choice; 4” 20W 4Ω Full Range Dual Cone (http://www.mcmelectronics.com/product/VISATON-FR10-2021-/55-4608)
2nd choice; 5” 15W 4Ω Slim Full Range Speaker (http://www.mcmelectronics.com/product/VISATON-FR10-2021-/55-4628)  

|                | Frequency Response | Power Rating (RMS)   | Audio Format  |
| -------------  | ------------------ | -------------------- | ------------- |
| 1st Choice     | 80Hz-20KHz         | 3.3-5V, 20mA-200mA   | .mp3          |
| Second Choice  | 70Hz-18KHz         | 3.3-5.5V, 20mA-200mA | .OGG          |

	Frequency Response	Power Rating (RMS) 	Sound Level (SPL)
1st choice 	80Hz-20KHz	20 Watt	86dB
2nd choice	70Hz-18KHz	15 Watt	85dB

The first choice was a smaller diameter and since it was a 20Watt speaker it matched up to the first choice audio amplifier. 


###Visual
1st choice; NeoPixel 1/4 60 Ring - WS2812 (https://www.adafruit.com/products/1768)
2nd choice; WS2812 LED’s (https://www.adafruit.com/products/1379)
	Interface type	PowerConsumption(MAX)	Package
1st choice 	1 wire PWM	#LEDX60mA/1000=3.6Amp	15  mounted on PCB
2nd choice	1 wire PWM	# of LED X60mA / 1000	Individually

The first choice was chosen because it required less soldering than the second choice which would require each WS2812 to be soldered. The first choice is also mounted on a PCB and when soldered will make a circle and therefore more options for effects would be possible. 

|                | Interface Type | Power Usage          | Audio Format  |
| -------------  | -------------  | -------------------- | ------------- |
| 1st Choice     | 2-Wire UART    | 3.3-5V, 20mA-200mA   | .mp3          |
| Second Choice  | 2-Wire UART    | 3.3-5.5V, 20mA-200mA | .OGG          |