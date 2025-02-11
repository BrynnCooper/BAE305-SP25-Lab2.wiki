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

_Figure 1. Series Circuit, Lab 2 Instructions_

To assemble this, we put the resistors in series by overlapping one end of each resistor with one end of the next one. We also put one end of R1 in the positive terminal and one end of R3 in the negative terminal. 


2. Next, we soldered the resistors and one end of two wires to a solder breadboard.
- We set the temperature of the soldering iron to 520 &deg;C.
- We tinned the soldering iron.
- We made contact with the soldering iron, the component to be soldered, and some solder. Below is a picture.

![image](https://github.com/user-attachments/assets/d35396af-b3d7-4352-a9e6-ac00dde4cc5f)


**Part 2: Parallel Circuit** 
2. To prepare for part 2 of the lab, we assembled the parallel circuit shown below on our breadboard. 

![image](https://github.com/user-attachments/assets/cd3e34ed-6910-4431-9fb7-3d627644b14e)

_Figure 2. Series-Parallel Circuit, Lab 2 Instructions_

To assemble this circuit, we connected R1 in series with R2 and R3, and we put R4 and R5 in parallel with R2 and R3 on the breadboard. We then connected the resistors to the positive and negative terminals with wires. Our assembled circuit is pictured below: 

![image](https://github.com/user-attachments/assets/c21f6f2f-3e24-49a7-a121-9cbd28e76ddc)

**Part 2.3: Thevenin and Norton**
1. We removed R5 from the circuit. This did not change the voltage in the circuit, but now the current only goes through either R2 and R3 or R4, not R5.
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

3. Next, we measured the current through all of the resistors in the circuit by **interrupting the flow of the current** between each resistor with the DMM. Below is a specific description of how we measured each individual current: 
* I1: The DMM was attached to one terminal of R1 and 1 terminal of R2. 
* I2/3: The DMM was attached to one terminal of R2 and one terminal of R3. 
* I4: The DMM was attached to one terminal of R4 and ground. 
* I5/IL: The DMM was attached to one terminal of R5 and ground. 

**Part 2.2 - KVL**
1. We measured the voltages across all of the resistors in the circuit by attaching the positive and negative leads of the DMM to each of the resistor terminals and measuring the voltages. 

**Part 2.3 - Thevenin and Norton**
1. We measured the voltage across R4 by connecting each wire of the DMM to each of the terminals of R4. 
2. We measured the Norton Current by putting the DMM to DC current and connected each wire of the DMM in series with the circuit
3. To measure Thevenin / Norton Resistance we short-circuited the power supply and sed the DMM to measure ohms.

# Test Results

**Part 1: Series Circuit**

**Use DMM to Verify Resistor Values**
|Expected Resistor Value (&Omega;)|Actual Resistor Value (&Omega;)|
|----------|----------|
|1k|1.007k|
|2.2k|2.2001k|
|2.2k|2.175k|
|5.1k|5.006k|
|4.7k|4.656k|
|6.8k|6.76k|
|15k|14.73k|
|220|217.6k|

**Voltage Drop Across Resistors**
|Expected Resistor Value (&Omega;)|Actual Resistor Value (&Omega;)|Voltage Drop (V)|
|----------|----------|----------|
|1k|1.007k|1.224|
|2.2k|2.001k|2.676|
|5.1k|5.006k|6.093|


**Current through circuit**
|Voltage (V)|Current(mA)|
|----------|----------|
|10|1.22|


**Part 2: Parallel Circuit**

**Verify Resistors**
|Expected Value|Actual Value|
|----------|----------|
|4.7|4.655|
|6.8|6.75|
|15|14.72|
|220|217.5|
|2.2|2.174|

**Currents Through Resistors**
|Current Label|Measured Value|
|----------|----------|
|I1|1.82|
|I2/3|0.17|
|I4|0.02|
|I5/IL|1.63|


**Part 2.2: KVL**

**Expected and Calculated Voltage Drop for Each Resistor**
|Voltage|Measured Magnitude (V)|Calcuated Voltages (V)|
|----------|----------|----------|
|V1|8.45|8.554|
|V2|1.115|1.156|
|V3|2.43|2.55|
|V4|3.5|3.59|


**Part 2.3: Thevenin and Norton**

**Thevenin-Norton Equivalents**
| |Measured|Calcuated|
|----------|----------|----------|
|Thevenin Voltage|9.64V|9.9V|
|Norton Current|2.58A|2.55A|
|Thevenin/Norton Resistance|3.775 k(&Omega;)|3.8 k(&Omega;)|


# Discussion

**Discussion Question 1: Are the measured currents in agreement with Kirchoff's Current Law?**

 Yes, the measured currents are in agreement with Kirchoff's Current Law. This law states that the total current entering a node equals the sum of current flowing out of the node. We know that it is an agreement because I_2/3 + I_4 + I_5 = I1. For example, 0.17 + 0.02 + 1.63 = 1.82 mA.

**Discussion Question 2: Compare the measured values and the calculated values. Are these in agreement with Kirchoff's Law?**

Yes, the measured values and calculated values are in agreement with Kirchoff's Voltage Law. This law states that the sum of all voltages around a node in a closed loop on a circuit is zero. We know this because V1 + V2 + V3 = 12V which was the voltage supplied in the D.C. Power Supply. Furthermore, V4 is an additional voltage of 3.5 V.


**Discussion Question 3: Calculate the power delivered by the power supply and the power dissipated by every resistor. Is the power delivered by the power supply equal to the total power dissipated?**

Power is equal to the current multiplied by the voltage. When calculating the power dissipated by every resistor we found the following:
* $P1 = 1.82 x 10^-3 x 8.554 = 0.01556 W$
* $P2 = 0.17 x 1.115 x 10^-3 = 1.96 x 10^-3 W$
* $P3 = 0.17 x 10^-3 x 2.43 = 4.131 x 10^-4 W$
* $P4 = 0.02 x 10^-3 x 3.5 = 7 x 10^-5 W$
* $P5=1.63 x 10^-3 x 3.59 = 0.00585 W$

The sum of the power dissipated in every resistor is 0.03 W. 
We also found the total power delivered by the power supply by using the same formula P = VA.

* $P_t = (15.495 V) x (3.64 * 10^-3) = .05 W$

Therefore, the power delivered by the power supply is roughly equal to the total power dissipated.
 
**Discussion Question 4: Using circuit analysis, calculate RTH, IN, and VTH, and compare them with the measured values. Are the calculated values in agreement with the measured values?**

To calculate Thevenin Resistance, we removed R4 from the circuit, labeling the top point a, and bottom point b, leaving them unconnected. Then we added R2 and R3 in series and used the parallel resistance equation with R1 to find the Thevenin Resistance of 3.8 Ohms.
$R_p = (1/R1 + 1/R2 + …) ^-1$

To find Thevenin Voltage, we first calculated the total resistance in the circuit which we found as 24.5 k&Omega;. Using Ohm’s Law V=IR, we used total voltage input (12 V) divided by total resistance to equal our current value of 0.5 mA. We then needed to find R_eq by using resistance laws, combining R2, R3, and R4 to find R_eq = 19.8 k &Omega;. We finally use V = IR again, multiplying 19.8 k&Omega; x 0.5 mA to find V_Th = 9.9 V.

To calculate for Thevenin Current, we simply used the Norton Equivalence equation I_N = V_Th / R_Th to divide our found Voltage by Resistance which gave us 2.55 A.

We found that our calculated values were in agreement with the measured values.

One unintentional design decision that affected our results happened during soldering. Our group accidentally made the solder too big on one of the connections, touching the melting tin onto another circuit unknowingly. This caused our protoboard to not read any voltages and be short-circuited. This is because the solder created an additional electrical connection between two nodes, and created a bridge between two points that should have been isolated. Thankfully, it was easy enough to go back in with the solder and remove some so it didn’t touch multiple nodes, but it sheds some light on the fact that small mistakes like that can make or break the integrity of the circuit. 

# Conclusion

In conclusion, the purpose of this lab was to apply what we have learned about series and parallel circuits and analyze them with Kirchhoff's Voltage Law, Kirchhoff's Current Law, and Thevenin's theorem. In the first part of this lab, we learned how to solder a basic series circuit. Next, we constructed a parallel circuit and applied KCL to verify our measured values for current and KVL to verify our measured values for voltage. Finally, we used Thevenin's theorem to verify our measured values for the short circuit that we created. 

Our biggest takeaway from this lab was how to assemble series and parallel circuits on our breadboard. This required some trial and error since we were out of practice, but we were able to successfully construct our circuits by the end of class. We also struggled calculating some of the Thevenin and Norton values, but we were able to figure it out after some in class discussion. 




