# Laboratory Report for Lab 3 of BAE305 Spring 2024 

# Lab 3 – Transistors as Switches

*By: Chloe Osborne and Emily Mallory*

**Submitted 2/17/2025** 

# Introduction/Summary 

Emily

# Materials/Testing Equipment 

- A Digital Multimeter 
- A DC Power supply 
- Resistors: 2.2Ω, 270Ω, 1kΩ 
- A LED (any type) 
- A sliding switch (from the Sparkfun inventor’s kit)-> we used a wire, taking it out and putting in back into the breadboard for on and off 
- An electric motor (from the Sparkfun inventor's kit) 
- A NTE 125 diode 
- A 1kΩ trimmer potentiometer 
- A TIP31C transistor

![image](https://github.com/user-attachments/assets/59985d22-0cc1-4650-a439-d932a24643a5)
> Picture 1; Digital Multimeter 

![image](https://github.com/user-attachments/assets/85e700c2-cb4a-4899-abbe-51467c618c86)
> Picture 2; DC Power Supply

![image](https://github.com/user-attachments/assets/87a82794-7fe0-425e-9bee-fffc900aed3c)
> Picture 3; All other testing materials: resistors, LED, electric motor, NTE 125 diode, 1kΩ potentiometer, TIP31C transistor (no sliding switch)


# Test Procedures
  
This lab is split into two different parts, Part 1 focusing on 

## Part 1- LED Driving Circuits 

### Step 1: Gather the resistors given and test their actual values vs expected. Make sure they fall in tolerance, making note in Table 1 if they do not.

### Step 2: Build the circuit from Figure __, and measure voltages at each labeled testing point. Record values in Table 2 and use said values to complete the table by using Ohm's Law to calculate the currents through R1.

### Step 3: Build the circuit from Figure __, and measure the voltages at each labeled testing point. Test point 7 is connected to the 5V DC output, while test point 1 is connected to the main output. Record values in Table __ and use said values to complete the rest of the table by using Ohm's Law to calculate the currents through R1 and R2.

### Step 4:

### Step 5:


## Part 2- Motor Driving Circuit 

### Step 1: Build the circuit shown below and

### Step 2:

### Step 3:

 
# Results 

### 1. The results obtained for  

![image](https://github.com/user-attachments/assets/b0cb1bd2-3551-4877-9c69-a72d26db2f1e)
> Table 1; Values of Resistors

They were measured and recorded, all fall within tolerance


### 2. The results obtained for  

![image](https://github.com/user-attachments/assets/29c9d05f-a001-4da1-ace7-d2a5a3434757)
> Table 2; Voltage Drop 

At first, we did across without taking right side of LED up & got 18.45mA. Then we took it out then got 11.55mA 

### 3. The results obtained for  

![image](https://github.com/user-attachments/assets/1ada7846-f158-4e98-b547-654c821f81b4)
> Table 3;  Measurements on a circuit with an LED Connected Through a Transistor

### 4. The results obtained for  

![image](https://github.com/user-attachments/assets/8e8e09bf-9dae-44a8-b718-3ec75f08083a)
> Table 4; Controlling LED Current using a Transistor

### 5. The results obtained for  

![image](https://github.com/user-attachments/assets/57b7e87d-8537-422c-a254-60fec114d7ee)
> Table 5; 


### Overall  
The results of all five tables above show that 

# Discussion 

### Part 1 Discussion Questions 

**Discussion Question 1:** How does the current through the LED compare between circuits 1 and 2?

The current through the LED in circuit 1 is _, while in circuit 2 the current is _. This is because 

**Discussion Question 2:** The datasheet mentions a maximum voltage drop (VCE) of 1.2V at saturation. We would like a much smaller value, such as the fraction of a volt that you measured in the first circuit across the switch, S1, when it is on. How does your measured VCE compare to the one listed in the datasheet? Do you think we are operating this transistor in the saturation region?  

Our measured VCE is ___ compared to the datasheet. This is because... The transistor seems to be operating in...

Use the fine control in the power supply to make sure the transistor is in the saturation region. What should you see happen to IC as you change the voltage? 

Changing the voltage causes the IC to ___.

### Part 2 Discussion Questions

**Discussion Question 1:** What is the voltage drop (VCE) across the transistor (Q1) when the motor is in the Fast setting? How does this compare with the circuit that drove the LED? 

The fast setting of the motor caused the voltage drop across the transistor to __

**Discussion Question 2:** How much current is going through the motor in the Fast setting? How does this compare to the current that the LED circuit used? If the switch was only just barely able to meet the current requirements of the LED, could it support the motor directly or would the transistor switch be required? 

The current going through the fast motor is _. This is __ compared to the current that the LED circuits used because . If the switch..

# Conclusion 

Emily

