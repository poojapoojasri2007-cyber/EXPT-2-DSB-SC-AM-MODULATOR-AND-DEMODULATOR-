# EXPT-2-DSB-SC-AM-MODULATOR-AND-DEMODULATOR-
Simulation of DSB-SC AM modulator and demodulator using SCILAB. This experiment demonstrates the generation of a Double Sideband Suppressed Carrier signal and recovery of the original message signal using coherent detection. Includes signal generation, modulation, demodulation and waveform analysis.
# AIM: 
DSB-SC-AM MODULATOR AND DEMODULATOR 
To write a program to perform DSBSC modulation and demodulation using 
SCI LAB and study its spectral characteristics 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB  
Note: Keep all the switch faults in off position 
# Algorithm: 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the message signal. 
 Amplitude: Maximum amplitude of the message signal. 
2. Generate Signals: 
 Message Signal: A sinusoidal signal that will be modulated. 
 Carrier Signal: A high-frequency sinusoidal signal used for modulation. 
3. DSBSC Modulation: 
 Modulated Signal: Multiply the message signal by the carrier signal to 
produce the DSBSC signal. 
4. DSBSC Demodulation: 
 Multiplication: Multiply the modulated signal by the carrier signal to get the 
product of the message signal with itself (i.e., the original message signal plus 
high-frequency components). 
 Low-pass Filtering: Apply a Butterworth low-pass filter to remove the high
frequency components and recover the original message signal. 
5. Visualization: 
Plot the message signal, carrier signal, DSBSC modulated signal, and the recovered signal 
after demodulation. 
# Procedure 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 
 Verify the generated waveform using Tabulation and Model Waveform 
# CODE
```
clc;
clear;
close;

Em=200
Fm=5
Ec=2000
Fc=10
Fs=20000
t=0:1/Fs:0.05;

am=Em*sin(2*%pi*Fm*t);
subplot(3,1,1);
plot(t,am);
title("Message Signal");

c=Ec*sin(2*%pi*Fc*t);
subplot(3,1,2);
plot(t,c);
title("Carrier Signal");

dsb=am .*c;
subplot(3,1,3);
plot(t,dsb);
title("DSB-Wave");
```
# TABULATION

<img width="894" height="1600" alt="image" src="https://github.com/user-attachments/assets/35a3a2ac-1759-4cc5-a612-2e38aed94d82" />

# CALCULATION
<img width="900" height="1600" alt="image" src="https://github.com/user-attachments/assets/7e580f91-87a6-4d5f-93fe-3438d0e459a9" />
<img width="1599" height="1531" alt="image" src="https://github.com/user-attachments/assets/8d0621a2-0a1d-4902-be3b-d5f7166aa08b" />


# MODEL GRAPH
<img width="1599" height="1498" alt="image" src="https://github.com/user-attachments/assets/78b26ead-e912-4902-9da1-418b8b868931" />

# RESULT

Thus, the Double sideband suppressed carrier (DSB-SC) using was successfully generated using Scilab.
