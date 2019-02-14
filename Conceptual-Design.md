# **Task 2.1**
 **Problem Definition:  Design a paper cutting machine which can cut the paper in the required dimension.The blades must not be exposed, it should alert the user about the start, progress and end of the process by producing a buzz. It should inform the user when wrong information is entered and the budget should not exceed Rs. 3500. It should be able to work on solar power when required.**

# **Task 2.2**

**2.2.1 Inputs and outputs of the system**

<table>
<tr>
<th>Inputs</th>
<th>Outputs</th>
</tr>
<tr>
<td> Energy: Electrical energy</td>
<td>Display the process of paper cutting i.e display the message when the paper is inserted, ask for the dimensions, display the message when the paper is being cut and when the the process is completed</td>
</tr>
<tr>
<td>Material:
Paper</td><td> Same paper cut into pieces as entered by the user.</td>
</tr>
<tr>
<td>Data:
The Dimensions</td><td>The user will be alerted about the error in the entered dimensions if exist.</td>
</tr>
</table>

**2.2.2 Black Box Model**

![](https://user-images.githubusercontent.com/46890807/52644866-aae53200-2f05-11e9-8641-e03de25ddebe.PNG)
## Task 2.3
**The functions of the system**
<table>
<tr><td>Accept the paper.</td></tr>
<tr><td>Accept the dimensions.</td></tr>
<tr><td>Verify the input</td></tr>
<tr><td>Cut the paper. </td></tr>
<tr><td>Indicate the user.</td></tr>
</table>

### 2.3.1 The Functional Tree

![](https://user-images.githubusercontent.com/46890807/52644521-0236d280-2f05-11e9-8b19-0ee6f6c0e051.PNG)
### 2.3.2 Glass box representation 
![](https://user-images.githubusercontent.com/46890807/52759359-943bf980-3031-11e9-95fd-74ce0996d47b.PNG)
## Task 2.4 

**The Morphological Chart**

<table>
<tr><th>Functions</th><th>Mean 1</th><th> Mean 2</th><th>Mean 3</th></tr>
<tr><th>Input Supply </th><td>AC Supply</td><td>DC Supply</td><td>Solar</td></tr>
<tr><th>Sensor</th><td>IR Sensor</td><td>Object Sensor</td><td>LDR Photo Sensor</td></tr>
<tr><th>Accepting Paper</th><td>Rollers</td><td>Sliders</td><td>Belt Pulley</td></tr>
<tr><th>Accepting Code</th><td>Button</td><td>Touch Screen</td><td>Voice</td></tr>
<tr><th>Cutting The Paper</th><td>Razor Blade</td><td>Rotatory Cutter</td><td>Laser</td></tr>
<tr><th>Indication</th><td>LCD Display</td><td>LED Light Blinking </td><td>Beep/Buzz Sound</td></tr>
<tr><th>Movement</th><td>Movement Of Paper</td><td>Movement Of Cutter</td><td>Manual movement</td></tr>
</table>

## Design Concepts:
**The following are the designs that can be considered:**

**Design 1**
![1. Geneva Mechanism](https://user-images.githubusercontent.com/46890807/52760460-9d2eca00-3035-11e9-921e-16c4bcb84a13.PNG)


**Design 2**
![2. Arduino](https://user-images.githubusercontent.com/46890807/52760515-cb140e80-3035-11e9-8a2e-f7f7d73d2965.PNG)


**Design 3**
![3. Laser Beam](https://user-images.githubusercontent.com/46890807/52760583-16c6b800-3036-11e9-9b52-d6b2816099c9.PNG)

**Design 4**
![4. Maunal](https://user-images.githubusercontent.com/46890807/52760654-555c7280-3036-11e9-9c15-0e5176557d8c.PNG)