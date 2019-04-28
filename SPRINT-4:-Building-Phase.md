#  SPRINT 4: Cutting The Paper
## Fabrication Plan: 
The use of Rack and Pinion is done in this sub system. The Blade that cuts the paper is attached to the rack in a vertical manner. The pinion is connected to a DC motor which turns in clockwise and Anticlockwise direction leading to the working of rack and pinion.
## Interaction Aspects:
![](https://user-images.githubusercontent.com/46890807/56864768-e6ab7600-69e3-11e9-8d71-5717f830e9e1.PNG)
## Circuit Diagram
![](https://user-images.githubusercontent.com/46973590/56867178-0355a700-6a00-11e9-9641-dfe14a8547ea.png)
## Sub-system:
![](https://user-images.githubusercontent.com/46890807/56866347-ae149800-69f5-11e9-9700-d7c367f64886.png)
## Program
**void setup() {**

  **// put your setup code here, to run once:**

**pinMode(8,OUTPUT);**

**pinMode(9,OUTPUT);**

**}**

**void loop() {**

**digitalWrite(8,HIGH);**

  **digitalWrite(9,LOW);**

  **delay(2500);**

  **digitalWrite(8,LOW);**

  **digitalWrite(9,HIGH);**

  **delay(2500);**

  
**}**


*******
## Bill Of Material:
|SL.NO|PART NAME|MATERIAL WITH WHICH THE PART IS MADE UP OFF|DESCRIPTION ABOUT PART|QUANTITY REQUIRED|FABRICATION IF NEEDED|
|-----|---------|-------------------------------------------|----------------------|-----------------|---------------------|

|1|CUTTER|HIGH CARBON STEEL,HIGH SPEED STEEL|DEVICE USED TO CUT PAPER|1||

