# Lab 4- Operational Amplifiers
***

### By: Will Faulkner and Lauren Lanham
### February 24, 2025

***
## Summary
&nbsp;&nbsp;&nbsp;&nbsp; This lab focuses on using operational amplifiers (Op Amps) to build basic amplifier and signal conditioning circuits and understand their performance limitations. Using the LM741 Op Amp, we created different circuits with Op Amps. We also measured key characteristics like gain using observations from the oscilloscope. Essential components for this lab include resistors, capacitors, a prototyping breadboard, power supplies, and measurement tools. We analyzed the performance of each circuit to theoretical expectations by examining gain and output voltage limits. This lab enhanced our practical skills and deepened our understanding of Op Amps and their applications.
## Materials
* A prototyping breadboard
* Resistors: 1 kilo-Ohm, 8.2 kilo-Ohm, two 68 kilo-Ohm, 150 kilo-ohm, 270 kilo-Ohm, 330 kilo-Ohm, 1.5 Mega-Ohm
* A LM741 Op Amp
* A 1 kilo-Ohm trimmer potentiometer

## Assembly Procedures
&nbsp;&nbsp;&nbsp;&nbsp; To complete this lab, three unique circuits were created. Circuit One was created using two 68 kilo-Ohm resistors, an LM471 Op Amp, a 1 kilo-Ohm trimmer potentiometer, and connections to both D.C. power sources. Figure 1 shows the schematic provided in the lab manual along with our complete circuit. Circuit Two was created using an 8.2 kilo-Ohm resistor, a 330 kilo-Ohm resistor, an LM741 Op Amp, the oscilloscope, the function generator, and one D.C Power Supplies. Figure 2 shows the schematic provided in the lab manual and our complete circuit. For this circuit, the function generator was connected to Vi and the D.C. power source was connected to the negative input. The 8.2 kilo-Ohm resistor served as our input resistor, while the 330 kilo-Ohm resistor was our feedback resistor. Circuit Three was created similarly to Circuit Two. Using the same equipment, the input resistor was exchanged for a 1 kilo-Ohm resistor and the feedback resistor was changed to 1.5 Mega-Ohm. The schematic for this circuit can be found in Figure 3. More about how we placed testing equipment such as the D.C. Power Supply, digital multimeter, function generator, and oscilloscope can be found in the Testing Equipment Section.

<figure>
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab4/blob/main/Lab4%20C1.png" width="400" height="300"
alt=" Schematic used to create Circuit One">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab4/blob/main/Inverting%20Op%20Amp.jpg" width="300" height="300"
alt="Image of circuit one created on a prototyping breadboard">
<figcaption> <h6> Figure 1. The schematic (left) provided in the lab manual to build Circuit 1 on a prototyping breadboard (right).</figcaption>
</figure>
</p>

<figure>
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab4/blob/main/Lab4%20C2.png" width="400" height="300"
alt=" Schematic used to create Circuit Two">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab4/blob/main/Moderate%20Gain.jpg" width="300" height="300"
alt="Image of circuit one created on a prototyping breadboard">
<figcaption> <h6> Figure 2. The schematic (left) provided in the lab manual to build Circuit 2 on a prototyping breadboard (right).</figcaption>
</figure>
</p>

<figure>
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab4/blob/main/Lab4%20C3.png" width="400" height="300"
alt=" Schematic used to create Circuit Three">
<figcaption> <h6> Figure 3. The schematic (left) provided in the lab manual to build Circuit 2 on a prototyping breadboard (right).</figcaption>
</figure>
</p>

## Test Equipment
* Two DC Power Supplies
* Two digital multimeters
* A function generator
* An oscilloscope
## Test Procedures
&nbsp;&nbsp;&nbsp;&nbsp; At the beginning of the lab, we tested all the resistors with a multimeter. It is important to know the actual resistance of the resistor. When you do the calculations, using the actual value will give you a better idea of what is happening with the measured data. The first circuit we built was a unity gain inverting op-amp. Refer to Figure 1 for the schematic. Using the potentiometer, we changed the output nine times between 15 volts and negative 15 volts. We used one digital multimeter to measure the voltage input and another to measure the voltage output. One D.C. power supply was set up to provide 15 volts to our circuit, while another was connected in reverse to supply negative 15 volts. Next, we created a moderate gain op-amp (see Figure two). The function generator was set to 100mV and 2 kHz. We then connected to V<sub>i</sub> to supply positive voltage. Like Circuit One a D.C. power supply was connected in reverse to provide the negative voltage for the op-amp. Using the oscilloscope, we calculated the gain of the circuit. Figure 4 shows how we calculated the gain by measuring the minimum and maximum voltages of the two voltages. After we recorded the data, we created a high gain inverting op amp in Figure three. This time, we set the function generator to 10mV and 2kHz, calculated the gain of the circuit, and swapped out our input and feedback resistor according to the Assembly Procedure. One D.C power supply was still connected in reverse to provide negative voltage. The same measurements were conducted as Circuit Two to calculate gain.
<figure>
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab4/blob/main/Oscilloscope%20Moderate%20Gain.jpg" width="500" height="450"
alt=" Screen of Oscilloscope used to calculate moderate gain">
<figcaption> <h6> Figure 4. Screen of the oscilloscope that we used to calculate moderate gain for our op-amp.</figcaption>
</figure>
</p>

## Test Results
<p align="left">
<caption> <h6> Table 1. A table showing our verified resistance value for each of the resistors used in this lab
.</caption>

|Resistor Value| Measured Resistance| Tolerance| Acceptable
|---|---|---|---|
|1 kilo-Ohm| 990 Ohms| 5%| Yes
| 4.7 kilo-Ohm| 4.724 kilo-Ohm| 5%| Yes
|8.2 kilo-Ohm| 8.14 kilo-Ohm| 5%| Yes
|68 kilo-Ohm| 66.9 kilo-Ohm| 5%| Yes
|68 kilo-Ohm| 67.4 kilo-Ohm| 5%| Yes
|150 kilo-Ohm| 148 kilo-Ohm| 5%| Yes
|270 kilo-Ohm| 265.5 kilo-Ohm| 5%| Yes
|330 kilo-Ohm| 332.5 kilo-Ohm|5% |Yes
|1.5 Mega-Ohm| 1.496 Mega-Ohm| 5%| Yes

<p align="left">
<caption> <h6> Table 2. A table created using Circuit One to show the limits of the LM471 operating amplifier.
</caption>

|Voltage in (V<sub>i</sub>) | Voltage Out (V<sub>o</sub>)| Expected Voltage Out (V<sub>o</sub>)| Measured Gain Expected Gain| Theoretical Gain (corrected to actual resistors)
|---|---|---|---|---|
|-14.98 Volts| 14.24 Volts| 15.09 Volts| 0.951 | 1.01
|-13.99 Volts| 14.24 Volts| 14.09 Volts|  1.018 | 1.0
|-12.01 Volts| 14.24 Volts| 12.10 Volts| 1.186 | 1.01
|-5.02 Volts| 9.19 Volts| 5.06 Volts| 1.831 | 1.01 
|0.1 Volts| 4.159 Volts| -0.10 Volts| -41.590| 1.01
|5.01 Volts| 2.122 Volts| -5.05 Volts| -0.424| 1.01
|12.02 Volts| 2.111 Volts| -12.09 Volts| -0.176| 1.01
|13.98 Volts| 2.113 Volts| -14.10 Volts| -0.151| 1.01
|15.90 Volts| 2.111 Volts| -15.11 Volts| -0.141| 1.01

<figure>
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab4/blob/main/Lab%204%20Circuit%201%20Graph.png" width="700" height="500"
alt="Figure 5. A graph showing Voltage Out vs. Voltage In with a plot of expected gain values.">
<figcaption> <h6> Figure 5. A graph showing Voltage Out vs. Voltage In with a plot of expected gain values. </figcaption>
</figure>
</p>

<p align="left">
<caption> <h6> Table 3. A table showing the calculated gain for the moderate gain and high gain operational amplifier circuits (Circuit Two and Circuit Three) and the theoretical gain.
.</caption>

|Circuit Number| Gain from Measured Voltage| Input Resistor| Output Resistor| Expected Gain
|---|---|---|---|---|
|Circuit Number 2| 41.875| 8.14 kilo-Ohm| 332.5 kilo-Ohm| 41
|Circuit Number 3| 117| 0.990 kilo-Ohm| 1.496 Mega-Ohm| 1511

## Discussions
### Circuit One
&nbsp;&nbsp;&nbsp;&nbsp; Evaluating our data from Circuit One we see the inverting operational amplifier performed very well. As seen in Table 2 we calculated gain based upon our input and output voltages. Since our two resistors were nearly identical, we expected to see a gain of 1.01. Comparing our estimated output voltages with the actual output and the calculated gain with what we measured we can say that for certain voltages this operational amplifier performs well. Once we started inputting positive voltage through Vi our gain and output voltages change drastically from what we expect to see. For this reason, we can say that the LM741 operational amplifier is not symmetric as the positive performance does not equal the negative performance. Figure 5 shows how the gain stayed relatively constant through our different voltages. Due to the scale of the graph, it makes it hard to see where the performance drops. Another thing we noticed was a very obscure point when we set the input voltage close to 0, which we are unsure if it is an error in our measurements or valid data. With more time we would have liked to repeat this circuit to validate our measurements
### Circuit Two
&nbsp;&nbsp;&nbsp;&nbsp; Circuit Two was a moderate gain inverting amplifier. As seen in Table 3, this circuit still performed well based on our expected gain. Similar to Circuit One our gain was calculated by taking V<sub>o</sub> and dividing it by V<sub>i</sub>. These values were determined using the oscilloscope as seen in. By dividing our feedback resistor by the input resistor we expected a gain of 41. Like Circuit One, this circuit did not reach the maximum output voltage possible by the LM471 operation amplifier as the values we measured and calculated were fairly similar.
### Circuit Three
&nbsp;&nbsp;&nbsp;&nbsp; Circuit 3 was very similar in setup to Circuit Two, however, the input resistor and feedback resistors were changed to create a high-gain inverting operating amplifier. However, this is when we started to see the maximum output voltage and the LM471 inverting operating amplifier. This circuit performed poorly as seen in Table 3. We expected a gain out of 1511 but only got a gain of 117. As we mentioned before this is because of the voltage output being limited by the amplifier. Every Op-Amp has a limiting voltage that can be output. In this circuit, we believe we reached that limit. Further investigations, analysis, or research would be needed to determine the exact maximum output voltage our LM741 op-amp can do.
## Conclusion
&nbsp;&nbsp;&nbsp;&nbsp; In conclusion, we constructed and analyzed various operational amplifier circuits. We measured key circuit characteristics and compared them to theoretical expectations. Our results demonstrated that while the LM741 operational amplifier performs well in basic amplification tasks, it has inherent limitations, such as restricted output voltage range and asymmetric behavior between positive and negative voltage performance. These deviations from ideal behavior highlight the practical constraints of real-world op-amp circuits, including saturation limits and non-ideal gain characteristics. By systematically varying circuit configurations and observing their effects, we gained a deeper understanding of op-amp behavior, reinforcing fundamental principles of signal conditioning and amplification. 
