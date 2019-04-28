# SPRINT 3: Notifying
### Fabrication Plan: A 16*2 Liquid Crystal Display Module is used to notify the user about the completion and processing of the process. 
### Interaction Aspects:
![](https://user-images.githubusercontent.com/46890807/56865104-d2697800-69e7-11e9-8df3-e35c77b9257a.PNG)
### Circuit Diagram
![](https://user-images.githubusercontent.com/46973590/56867063-8fff6580-69fe-11e9-8660-ec32aeaff81b.png)
### Sub-System Photo:
![](https://user-images.githubusercontent.com/46890807/56866326-65f57580-69f5-11e9-926d-cd589c636782.png)
### Program:

**#include <LiquidCrystal.h>**


**const int rs = 12, en = 11, d4 = 5, d5 = 4, d6 = 3, d7 = 2;**

**LiquidCrystal lcd(rs, en, d4, d5, d6, d7);**


**void setup() {**

  **// set up the LCD's number of columns and rows:**

  **lcd.begin(16, 2);**

  
  **lcd.print("Processing!!");**
}



void loop() {

  // set the cursor to column 0, line 1


  // (note: line 1 is the second row, since counting begins with 0):

  lcd.setCursor(0, 1);

  // print the number of seconds since reset:

  lcd.print(millis() / 1000);

}
## Bill Of Material:
|SL.NO|PART NAME|MATERIAL WITH WHICH THE PART IS MADE UP OFF|DESCRIPTION ABOUT PART|QUANTITY REQUIRED|FABRICATION IF NEEDED|
|-----|---------|-------------------------------------------|----------------------|-----------------|---------------------|
|1|O LED DISPLAY|ORGANIC MOLECULES OR POLYMERS|FLAT SCREEN DISPLAY SIMILAR TO LCD, IT HAS SIX LAYERS|1||



