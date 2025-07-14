# Introduction 

The issue of having a desired voltage that differs from available voltage sources can be solved with transformers. Although they can be purchased, it may be challenging to find one that meets your specific needs. Thankfully, they are simple enough to make. This guide focuses specifically on powdered micrometal toroidal transformers with resonant frequencies from 1 MHz to 8 MHz.

# What is a Transformer?
[Basic schematic of a transformer]: #
<div align="center">
<img width="350" height="251" alt="image" src="https://github.com/user-attachments/assets/2a533172-116a-4c9c-bf3a-a0662592e8f5" />

*Basic schematic of a transformer*
</div>

A transformer is a device that transfers electrical energy between circuits. They take in a primary voltage and output a secondary voltage, each one passing through its respective wire and windings. They are used to change AC voltage levels, either increasing or decreasing a secondary voltage. 
Transformers use the law of the conservation of energy, which states that energy cannot be created or destroyed. Therefore, the total power output is equal to the power input. Real transformers experience losses in output power due to factors like winding resistance, eddy currents, and heat.

# Design Considerations
## Wire Gauge

When choosing what wire gauge to use, you must take into account the expected maximum current that may pass through the wire and the wire’s current capacity.

At higher alternating current frequencies, the skin effect occurs, which increases the current density near the surface of the conductor and decreases it towards the center of the conductor. It effectively reduces the conductive area of the wire, making it so that only the skin, a region that extends a certain depth into the wire, conducts electricity. The area of the conductive skin decreases as the frequency increases, which results in an increased AC resistance throughout the wire, causing a loss in energy efficiency.

The gauge of the wire only affects the frequency at which the skin effect starts to affect the wire, since higher-gauge wires begin experiencing the skin effect at high frequencies when compared to lower-gauge wires.

[Skin effect diagram]: #
<div align= "center">
<img width="196" height="168" alt="image" src="https://github.com/user-attachments/assets/354a12e0-7857-4594-b805-7b3288d357b3" />

*Cross-section of a conductive wire experiencing the skin effect*
</div>

In general, the wire gauge does not significantly affect the performance of the transformer if it is operating safely within the wire’s current capacity. At high frequencies, the difference in skin depth between wire gauges that are close in size (e.g., 20-gauge and 24-gauge) is negligible. To effectively mitigate the skin effect, Litz wire is recommended. 
Core Material

Different core materials operate at different frequencies and can withstand different strengths of magnetic fields before becoming magnetically saturated.
	
Magnetic saturation occurs when the externally applied magnetic field cannot increase the magnetization of the material further. Magnetic remanence is the material's tendency to maintain a magnetic field after an external magnetic field that was applied to it has dissipated. When combined, these effects can create a permanent magnet. If these fields are unwanted, they result in decreased power efficiency.

The core material that will be used in this guide is a micrometal powdered iron, which demonstrates high saturation values and a frequency range between kHz and MHz. Thanks to the properties of the material, magnetic remanence and saturation are not a concern.

# Toroidal Transformers
[Schematic of a toroidal transformer]: #
<div align="center">
<img width="654" height="245" alt="image" src="https://github.com/user-attachments/assets/3ad791c4-8781-4b70-91bc-349fd7afdb22" />

*Schematic of a toroidal transformer*
</div>

Transformer cores come in different shapes according to the required functionality of the transformer. For our purposes, a toroidal core will be used, as it has high energy efficiency and is simplest to construct. 

## Significant Parameters in a Toroidal Transformer
### Number of Windings
The ratio of the number of secondary and primary windings affects the secondary voltage, the resonant frequency, and the quality factor. The change in secondary voltage is predicted by:

[Ratio between primary and secondary voltage, and primary and secondary turns]: #
<div align="center">
<img width="137" height="65" alt="image" src="https://github.com/user-attachments/assets/708812d3-f8eb-4716-b8c0-c473023737fe" />
</div>
[Different number of windings of toroidal transformers photo]: #
<div align="center">
<img width="620" height="208" alt="image" src="https://github.com/user-attachments/assets/91685653-11a9-4d1e-89f5-4cee5a7075aa" />

32 secondary windings (left) and 16 secondary windings (right)
</div>

### Secondary Windings Coverage
The angle covered by the secondary windings affects the resonant frequency, the quality factor, and energy efficiency. 

[Different area coverage of toroidal transformers photo]: #
<div align="center">
<img width="614" height="203" alt="image" src="https://github.com/user-attachments/assets/f72cb2ca-3046-45ea-89f7-41e9523b8d4a" />

*Maximum secondary winding coverage (left) and 180° of secondary winding coverage (right)*
</div>