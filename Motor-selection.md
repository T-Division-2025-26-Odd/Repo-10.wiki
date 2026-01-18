ARROW FIRING BOT – Motor Calculations
This repository contains the motor selection methodology and calculations for the ARROW FIRING BOT project, where motors are selected primarily based on required torque and then matched with suitable RPM.

## DC MOTOR
1. Given Data

Motor speed:
N=10 rpm

Wheel radius:
r=2.15 cm=0.0215 m

Load (weight):
W=1872.73 g=1.87273 kg

Supply voltage: 12 V

2. Coefficient of Friction (Aluminium Rod on Aluminium Sheet)

Typical kinetic coefficient of friction for aluminium-on-aluminium:
μ=0.4
	​


3. Horizontal Force Calculation

Formula:

F=μ×W
F=0.4×1.87273=0.7491
	​

4. Torque Calculation

Formula:

T=F×r
T=0.7491×0.0215=0.0161 N-m
	​

5. Convert Torque to kg-cm (Rated Torque)
1
 
1 N-m=10.197 kg-cm

T=0.0161×10.197=0.164 kg-cm
	​

 Rated Torque at 12 V

T≈0.164 kg-cm
	​

6. Power Calculation

Power–speed–torque relationship:

𝑃=2𝜋𝑁T/60
𝑃=2𝜋×10×0.0161/60
𝑃=0.0169W

7. Final Results Summary
Parameter	Value
Speed	10 rpm
Torque	0.0161 N·m
Rated Torque @ 12 V	0.164 kg·cm
Power	0.017 W
Coefficient of friction (Aluminium)	0.4



## SERVO MOTOR CALCULATIONS

 Given:

Weight used directly:  
W = 2 kg

 Wheel radius:
r = 2.15 cm

Torque required:
T = W × r  
T = 2 × 2.15  
T = 4.3 kg-cm


Total torque (including F.O.S = 1.5):
T = 4.3 × 1.5  
T = 6.45 kg-cm