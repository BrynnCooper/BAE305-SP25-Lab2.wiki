# BAE305-SP25-Lab2
Elizabeth’s and Brynn's Lab 2 Report
# Laboratory Report for Lab 2 of BAE305 Spring 2024
# Lab 2 – Basic Circuits
* By: Brynn Cooper and Elizabeth Frericks
* Date Submitted: 2/10/2025

# Summary

The goal of this lab is to learn how to determine voltage and current through an electric circuit and how to apply Kirchoff's voltage law, Kirchoff's current law, and Ohm's law. We measured current and voltage using a series circuit, soldering, a prototype parallel circuit and the superposition theorem. 

# Materials

* Soldering Station
* Piece of Solder: Tin Wire
* Solder Protoboard
* 8 resistors

# Assembly Procedures

**Part 1: Series Circuit** 
1. After testing the resistor values with the DMM, we assembled the circuit pictured below: 

![image](https://github.com/user-attachments/assets/88ec461e-b954-4363-aee2-12b683ba3f2d)

To assemble this, we put the resistors in series by overlapping one end of each resister with one end of the next one. We also put one end of R1 in the positive terminal and one end of R3 in the negative terminal. 


2. Next, we soldered the resistors and one end of two wires to a solder bread board.
- We set the temperature of the soldering iron to 700 &deg;C.
- We tinned the soldering iron.
- We made contact of the soldering iron, the component to be soldered, and some solder. Below is a picture.

**Part 2: Parallel Circuit** 
2. To prepare for part 2 of the lab, we assembled the parallel circuit shown below on our breadboard. 

![image](https://github.com/user-attachments/assets/cd3e34ed-6910-4431-9fb7-3d627644b14e)

To assemble this circuit, we connected R1 in series with R2 and R3, and we put R4 and R5 in parallel with R2 and R3 on the breadboard. We then connected the resistors to the positive and negative terminals with wires. Our assembled circuit is pictured below: 

**Part 2.3: Thevenin and Norton**
1. We removed R5 from the circuit. This did not change the Voltage in the circuit, but now the current only goes through either R2 and R3 or R4, not R5.
2. Next, we set the DMM in DC current mode and connected it to the terminals of R4  to create a short circuit and measure the Norton Current. 
3. Finally, we removed the Power Supply leads from the circuit and replaced it with one wire joining R1 with R3 and R4. 

# Test Equipment
1. Fluke 87 V Digital Multimeter
2. D.C. Power Supply

# Test Procedures

**Part 1 - Series Circuit**
1. First, we used the DMM to verify resistor values by attaching the positive lead to terminal 1 of a resistor and attaching the negative lead to terminal 2 of a resistor and repeating this for every resistor. 

2. Next, we used the DMM to measure the voltage drop across each resistor connecting the positive and negative leads of the DMM to terminals 1 and 2 of each resistor and measuring the voltage. This put the DMM in parallel with the resistor it was measuring to measure the voltage drop accurately. 

3. Next, we measured the current in the circuit by putting the DMM in series with the other elements. We did this by attaching the DMM between the power supply and the circuit. 

**Part 2 - Parallel Circuit**
1. First, we used the DMM to verify resistor values by attaching the positive lead to terminal 1 of a resistor and attaching the negative lead to terminal 2 of a resistor and repeating this for every resistor.

2. Next, we verified that the DC Power Supply was within 0.1V of the stated voltage by attaching the wires from the power supply to the DMM and measuring the voltage. 

3. Next, we measured the current through all of the resistors in the circuit by interrupting the flow of the current between each resistor with the DMM. Below is a specific description of how we measured each individual current: 
* I1: The DMM was attached to one terminal of R1 and 1 terminal of R2. 
* I2/3: The DMM was attached to one terminal of R2 and one terminal of R3. 
* I4: The DMM was attached to one terminal of R4 and ground. 
* I5/IL: The DMM was attached to one terminal of R5 and ground. 

**Part 2.2 - KVL**
1. We measured the voltages across all of the resistors in the circuit by attaching the positive and negative leads of the DMM to each of the resistors terminals and measuring the voltages. 

**Part 2.3 - Thevenin and Norton**
1. We measured the voltage across R4 by connecting each wire of the DMM to each of the terminals of R4. 

# Test Results
The results obtained for step 1.1 of this lab are shown in the table below.

**Voltage Drop Across Resistors**
|Expected Resistor Value (&Omega;)|Actual Resistor Value (&Omega;)|Voltage Drop (V)|
|----------|----------|----------|
|1k|1.007k|1.224|
|2.2k|2.001k|2.676|
|5.1k|5.006k|6.093|

   
2. The results obtained for step 1.2 of this lab are shown in the table below.

**Current through circuit**
|Voltage (V)|Current(mA)|
|----------|----------|
|10|1.22|
##


3. The results obtained for step 1.3 of this lab are shown in the table below.

**Verify Resistors**
|Expected Value|Actual Value|
|----------|----------|
|4.7|4.655|
|6.8|6.75|
|15|14.72|
|220|217.5|
|2.2|1.74|

**Part 2.3: Thevenin-Norton Equivalents**
| |Measured|Calcuated|
|----------|----------|----------|
|Thevenin VOltage|9.64V|9.9V|
|Norton Current|2.58A|2.55A|
|Thevenin/Norton Resistance|3.775(&Omega;)|3.8(&Omega;)|




# Discussion
Answer every the lab questions in this section. You should do it within a written paragraph like the next one.

Discussion Question 1: Are the measured currents in agreement with Kirchoff's Current Law?
 Yes, the measured currents are in agreement with Kirchoff's Current Law. 

Discussion Question 2: Compare the measured values and the calculated values. Are these in agreement with Kirchoff's Law? 

Discussion Question 3: Calculate the power delivered by the power supply and the power dissipated by every resistor. Is the power delivered by the power supply equal to the total power dissipated? 

Discussion Question 4: Using circuit analysis, calculate RTH, IN, and VTH, and compare them with the measured values. Are the calculated values in agreement with the measured values?

Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?

Think about the lab exercises and make any interesting observation or analysis in this section too. Show that you learned something in this lab.

# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).

In summary, we measured the resistance using the DMM we found out that most of the resistors fell within the tolerance.
We also used a sensor and an Arduino controller to read a physical value. The error was acceptable/ too large. I think the resistance and capacitance measurements were long and repetitive, a better use of this time would have been to use the mathematical options of the oscilloscope.


