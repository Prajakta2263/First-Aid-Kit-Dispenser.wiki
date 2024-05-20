# VIRTUAL IMPLEMENTATION (3D MODEL) -
![Screenshot (55)](https://user-images.githubusercontent.com/105410071/185954333-2e6cc90d-fc58-43c1-a29e-a63a4b100df1.png)
PILL DISPENSING - ![Screenshot (53)](https://user-images.githubusercontent.com/105410071/185970221-d332f1a9-3630-47e6-8f0d-c40d2c3574ff.png)
COTTON DISPENSING - ![Screenshot (54)](https://user-images.githubusercontent.com/105410071/185970950-373bff29-dcf1-48fa-8c85-b331be5e1ff0.png)
GAUZE DISPENSING - ![Screenshot (56)](https://user-images.githubusercontent.com/105410071/186060262-053bba6c-fdfa-4a85-8d25-e70a8169a8b2.png)


# VOLUME AND MASS -
 Total volume of the model is =1.66m^3.
## mass calculation:
Mass=M=density * volume* 
### For metal(steel): 
* M=1.66 * 7.8 
* M=12.95kg.
### For wood:
* M=1.66 * 1.2 
* M=2kg.
### For acrylic:
* M=1.66 * 1.19
* M=2kg
### Mass of Roller : 
M=0.125 grams 

### Force:  
frictional force=0.47 * 0.125   (0.47 is the coefficient of friction for steel and iron)
 = 0.05kg

F=f + m

 =0.05 + 0.125

 =0.175Kg

### Torque: 
T=0.175 * 0.95 * 1.2     (1.2 is factor of safety)
=0.199 Kg-cm

-> Motor Required according to the calculation is of 1000 rpm
-> but according to our requirement we are selecting a motor of 60 rpm.

# Adaptor selection

### for actuators : 

-> Servo motor current is of 650mA

-> DC motor current is of 300mA

-> Total current is (2*650+300)*1.5=2400mA

____ ADAPTOR NEEDED FOR ACTUATORS IS 12 V AND 2.5 AMPS ____

### for sensors :

->current through arduino is 200mA

->current through IR sensor is 200mA

-> Total current is (2*200+200+200)*1.5=1200mA

____ ADAPTOR NEEDED FOR SENSORS IS 5 V AND 1.5 AMPS ____




  

