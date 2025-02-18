# Laboratory Report for Lab 3 of BAE305 Spring 2024 

# Lab 3 – Transistors as Switches

*By: Chloe Osborne and Emily Mallory*

**Submitted 2/17/2025** 

# Introduction/Summary 

The goal of this lab is to learn more about diodes and transistors. We will do this by building several different circuits consisting of different components, such as LED's, motors, switches, and potentiometers. 

The lab is divided into two main parts: The first is LED Driving Circuits where we will build circuits to operate an LED using a transistor and watch how the transistor operates as a switch and current control device. By measuring voltages and calculating currents, we will analyze the values measured in different operating conditions. The second is the Motor Driving Circuit, where we will use a transistor to control the speed of a motor. By adjusting voltages through a potentiometer, we will observe how transistor behavior affects current flow and motor speed. We will also analyze how these devices behave in different operating modes and compare their effects. By measuring voltages and currents at different specified testing points, we saw how the transistor's operating modes can affect the behaviors of an LED and motor.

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

### Step 2: Build the circuit from Figure 1, and measure voltages at each labeled testing point. Record values in Table 2 and use said values to calculate the currents through LED1 when switch is both on and off.
![image](https://github.com/user-attachments/assets/a75799ca-38da-40a4-9545-414d829ff90f)

> Figure 1: An LED connected directly to a switch.


### Step 3: Build the circuit from Figure 2, and measure the voltages at each labeled testing point. Test point 7 is connected to the 5V DC output, while test point 1 is connected to the main output. Record values in Table 3 and use said values to calculate the currents through LED1 and R2 when switch is both on and off.
![image](https://github.com/user-attachments/assets/1928ba33-10a5-44f0-8020-cfa33600d986)

> Figure 2: LED driven by a transistor with a fixed current.

### Step 4: Build the circuit from Figure 3, and measure the voltages at each labeled test point. Use the potentiometer to change the voltage at Test Point 6 and take the measurements when LED is dim, bright, and at two midpoints. Record values in Table 4, and use said values to calculate the currents through LED1, R2, and the gain when LED is dim, bright, and at two midpoints.
![image](https://github.com/user-attachments/assets/97d6fee3-9416-4a59-a031-2ef98f518fe1)

> Figure 3: Controlling LED current using a transistor.


## Part 2- Motor Driving Circuit 

### Step 1: Build the circuit from Figure 4, and measure the voltages at each labeled test point. Take the slow motor measurements at the lowest voltage at Test Point 6 by changing the potentiometer to where the motor appears to spin the slowest Take the fast motor measurements at the lowest voltage at Test Point 6 by changing the potentiometer to where the motor appears to spin the fastest. 
![image](https://github.com/user-attachments/assets/f198c15a-2870-4c8b-bcfc-92fc3330fed8)

> Figure 4: Controlling motor current and speed using a transistor.


### Step 2: Record the voltages across the different test points in Table 5 and the currents through the components M1, R2, and the gain.

 
# Results 

### 1. The results obtained for identifying resistor values and measuring all of them using the DMM.

![image](https://github.com/user-attachments/assets/b0cb1bd2-3551-4877-9c69-a72d26db2f1e)
> Table 1; Resistance of all resistors used in lab

They were measured and recorded, and all fall within tolerance.

### 2. The results obtained for this step voltage and current measured (using the DMM) with the switch ON and OFF. This showed directly how voltage through different test points, different components, and through the LED change when switch is ON and OFF. In our case the switch was a wire we had inserted in the breadboard for "ON" and pulled out one side to for measuring "OFF" values. 

![image](https://github.com/user-attachments/assets/29c9d05f-a001-4da1-ace7-d2a5a3434757)
> Table 2; Measurements in a Circuit with an LED directly connected to a a switch- in our case a wire we had in the breadboard for "ON" and pulled one side out for "OFF"

At first, we measured current through the LED across the LED itself without taking right side of LED up. This value was 18.45mA. Then we took the measurement the correct way and read 11.55mA. 

### 3. The results obtained for this step are voltage and current measured (using the DMM) with the switch ON and OFF, very similarly to Step 2, but this is a different circuit with a transistor added. This showed directly how voltage through different test points, different components, and through the LED and R2 current when switch is ON and OFF. 

![image](https://github.com/user-attachments/assets/1ada7846-f158-4e98-b547-654c821f81b4)
> Table 3;  Measuring voltage drop and current in a circuit with an LED Connected through a transistor

### 4. The results obtained for this step are using the transistor to dim and brighten the LED and measure (using the DMM) both voltage and current at these dim, midpoint (two times), and bright levels. The table shows the trends of voltage increasing or decreasing at different components and test spots, as well as the LED and R2 increasing as it gets brighter and R2 remaining constant.

![image](https://github.com/user-attachments/assets/8e8e09bf-9dae-44a8-b718-3ec75f08083a)
> Table 4; Controlling LED Brightness using a transistor

### 5. The results obtained for this step are measuring voltage and current across (using the DMM) with the motor, using the transistor to control the different speeds of the motor for testing. 

![image](https://github.com/user-attachments/assets/2bf7188d-6e64-4f85-96ca-796467fd8003)
> Table 5; Controlling motor speed using the transistor

### Overall  
The results of all five tables above lead to the overall learning takeaway of how transistors are used as switches in both an LED as well as the motor. Table 1, is something we do every lab, to make sure our results reflect the exact resistance of the resistors given. Table 2 is a simple circuit that introduced the concept of the switch and measuring the voltage drop through various points, components, and the current that was through the LED. Table 2 shows ___. Table 3 introduces the transistor but measures voltage drop and current with switch ON and OFF. Table 3 shows ___. Table 4 uses this transistor, that was introduced in Table 3's step, to dim the LED put it at midpoint, and make the LED very bright. Table 4 shows us that ___. Table 5 has the same components of Table 4, but a motor is used instead of an LED, and this introduces the motor controlling the current. Table 5 shows us ____. 

# Discussion 

### Part 1 Discussion Questions 

**Discussion Question 1:** How does the current through the LED compare between circuits 1 and 2?

The current through the LED in circuit 1 is 11.55 mA, and in circuit 2 the current is 11.45mA. The current is virtually the same because the circuits are the exact same leading up the the LED. 

**Discussion Question 2:** The datasheet mentions a maximum voltage drop (VCE) of 1.2V at saturation. We would like a much smaller value, such as the fraction of a volt that you measured in the first circuit across the switch, S1, when it is on. How does your measured VCE compare to the one listed in the datasheet? Do you think we are operating this transistor in the saturation region?  

Our measured VCE (voltage drop) is 0.001V. This is practically 0 V, which is practically 0.1% of  maximum voltage drop. The transistor seems to be operating NOT in the saturation region because voltage is so low. 

Use the fine control in the power supply to make sure the transistor is in the saturation region. What should you see happen to IC as you change the voltage? 

Changing the voltage causes the IC to ___.

### Part 2 Discussion Questions

**Discussion Question 1:** What is the voltage drop (VCE) across the transistor (Q1) when the motor is in the Fast setting? How does this compare with the circuit that drove the LED? 

The fast setting of the motor caused the voltage drop across the transistor (R2?) to be ___. This compares to be the same to the circuit that drove the LED with the voltage drop being ___. 

**Discussion Question 2:** How much current is going through the motor in the Fast setting? How does this compare to the current that the LED circuit used? If the switch was only just barely able to meet the current requirements of the LED, could it support the motor directly or would the transistor switch be required? 

The current going through the fast motor is 113.8 mA. This is significantly higher compared to the current of the LED circuit, 11.32 mA. If the switch..

# Conclusion 

Overall, in _Lab 3-Let's Switch: Transistors as Switches_, we explored how transistors work by using them to control an LED and a motor. We measured voltages and currents to see how transistors allow us to adjust brightness and motor speed. Transistors let us control the amount of electricity flowing through a circuit at any given time, instead of just turning the power on and off. Each step of this lab allowed us to observe the way transistors affect voltages and currents through different components and at different points throughout a circuit. Through our measurements, we observed that changing the flow of a circuit with a transistor can have a large effect on voltage and current at some points on a circuit, and have a small effect on other points. 

Overall, this lab taught us the importance of repeated measurements with the same circuit to see how slightly changing the flow with a transistor can affect the voltage and current flowing through a system. This lab also showed how important transistors are in electronics. They help regulate power, making them helpful in everything from small circuits to complicated systems that will be used in our future. By understanding their behavior, we can design better circuits for different applications.

