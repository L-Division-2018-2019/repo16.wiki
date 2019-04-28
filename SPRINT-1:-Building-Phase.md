# SPRINT 1: Accepting the paper 
## Fabrication Plan:
This phase includes the assembly of a wooden board. Two C-Channels is drilled on the wood at a distance of between them.L-Clamp is attached on the C-Channel horizontally.This subsystem is made to hold the entire model.
A Roller( 3 wheels) are used to accept the paper and move it forward. The Rollers are attached to a steel rod. The rod is in-turn is connected to the Stepper Motor (Nema 17). The rotation of the stepper motor leads to rotation of the roller.
## Interaction Aspect:
![](https://user-images.githubusercontent.com/46890807/56865607-b1a42100-69ed-11e9-95df-e2c68148c740.PNG)

## Circuit Diagram
![](https://user-images.githubusercontent.com/46973590/56866263-d2bc4000-69f4-11e9-81b2-76839bca7486.png)
## Sub-System Photo:
![](https://user-images.githubusercontent.com/46890807/56866378-077cc700-69f6-11e9-8a67-08ab85b2d828.png)
## Program
**const int stepPin = 3; **

**const int dirPin = 4; **

 
**void setup() {**

  **// Sets the two pins as Outputs**

  **pinMode(stepPin,OUTPUT); **

  **pinMode(dirPin,OUTPUT);**

**}**

**void loop() {**

  **digitalWrite(dirPin,HIGH); // Enables the motor to move in a particular direction**

  **// Makes 200 pulses for making one full cycle rotation**

  **for(int x = 0; x < 1000 ; x++) **

  **{**

    **digitalWrite(stepPin,HIGH); **

    **delayMicroseconds(500); **

    **digitalWrite(stepPin,LOW); **

    **delayMicroseconds(500); **

  **}**

  **delay(1000); // One second delay**

## Bill Of Material
|SL.NO|PART NAME|MATERIAL WITH WHICH THE PART IS MADE UP OFF|DESCRIPTION ABOUT PART|QUANTITY REQUIRED|FABRICATION IF NEEDED|
|-----|---------|-------------------------------------------|----------------------|-----------------|---------------------|
|1|WOODEN BLOCK|WOOD||1||
|2|ARDUINO MEGA|INPUT OUTPUT PINS,CRYSTAL OSCILLATOR|IT HAS 54 INPUT AND OUTPUT PINS,A USB CONNECTION,A POWER JACK AND RESET BUTTON|1||
|3|PCB TERMINAL|PAPER REINFORCED PHENOLIC RESIN|INSULATED DEVICES THAT MOUNT ON PRINTED CIRCUIT BOARDS AND SECURE TWO OR MORE WIRES TOGETHER|2||
|4|CUTTER|HIGH CARBON STEEL,HIGH SPEED STEEL|DEVICE USED TO CUT PAPER|1||


