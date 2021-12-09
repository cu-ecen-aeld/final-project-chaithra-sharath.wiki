## Demo video outline

The page describes Chaithra's contributions to AESD project

## Demo video outline

### Outline :

1. Description of the project and motivation

2. Walkthrough block diagram

3. Show the set up and the sensors used

4. Demo the project

5. Once the project completes execution, show the matrix printed at server and client. Show LCD output. 

### Challenges:

1. One solar cell was too small to scan or test any object. So we had to go with two solar cells. 

2. The LED array brightness was too bright and light dispersed over the object and the solar cell still read it as a "1". Too less brightness was giving a false '0'. We had to find the correct brightness which best suits our requirement and place the array at the right distance from the solar cell. If we had used an ADC to translate Solar cell voltage, this problem could have been avoided. Due to time constraints and the complexity of implementing differential read we could not implement this. 

### Lessons learned:

1. Implementation of GPIO read, SPI on buildroot. 

2. Send, receive data over SSH. 

3. Implementation of LCD on Buildroot. 

## Demo video link

[Google drive link](https://drive.google.com/file/d/1wYzMX-h_7sxUKfBf0EAS1R-j5JIcwm7U/view?usp=sharing)
