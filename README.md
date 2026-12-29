# EXPT-4-GENERATION-AND-DETECTION-OF-FM
Generation and detection of Frequency Modulation (FM) using SCILAB. Demonstrates FM signal generation by varying the carrier frequency according to the message signal and recovering the original message signal using frequency demodulation. Includes simulation and waveform analysis.
# AIM: 
To write a program for Frequency Modulation and Demodulation using SCILAB and to observe 
and measure the frequency deviation and the modulation index of FM. 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB 
# THEORY: 
Frequency modulation is a type of modulation in which the frequency of the high frequency 
(carrier) is varied in accordance with the instantaneous value of the modulating signal. 
FREQUENCY DEVIATION f and MODULATION INDEX m f : 
The frequency deviation f represents the maximum shift between the   modulated signal 
frequency, over and under the frequency of the carrier. 
We define modulation index m f  the ratio between f and the modulating frequency 
m=  f / fm 
# FREQUENCY MODULATION GENERATION: 
The circuits used to generate a frequency modulation must vary the frequency of a high 
frequency signal (carrier) as function of the amplitude of a low frequency signal (modulating signal). In 
practice there are two main methods used to generate FM. 
# Algorithm 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the modulating signal. 
 Beta: Modulation index, which controls the extent of frequency deviation. 
2. Generate Signals: 
 modulating_signal: Sinusoidal signal used for modulation. 
 carrier_signal: The high-frequency carrier signal. 
 modulated_signal: FM modulated signal calculated by varying the carrier frequency according 
to the modulating signal. 
3. FM Modulation: 
 Modulated_signal is obtained by modulating the carrier signal with the modulating signal. 
4. FM Demodulation: 
 Differentiation: Computes the derivative of the modulated signal to extract frequency 
variations. 
 Envelope Detection: Takes the absolute value to retrieve the envelope of the signal. 
 Low-pass Filtering: Applies a Butterworth low-pass filter to smooth the envelope and recover 
the original modulating signal. 
5. Visualization: 
 Plots the modulating signal, carrier signal, FM modulated signal, and demodulated signal for 
analysis. 
# PROCEDURE 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 
# PROGRAM
<img width="1147" height="1298" alt="image" src="https://github.com/user-attachments/assets/57ebf12a-44ca-4fbe-86e5-edb2fc0941e8" />
<img width="974" height="1600" alt="image" src="https://github.com/user-attachments/assets/c38d810e-da12-40e5-9115-c616f860ab55" />

# TABULATION 
<img width="852" height="1600" alt="image" src="https://github.com/user-attachments/assets/0981a577-9677-47fc-852f-c6850c3bd026" />

# CALCULATION 
<img width="879" height="1600" alt="image" src="https://github.com/user-attachments/assets/88ef0dac-b279-462b-b5e1-4f5c22aaab50" />
<img width="899" height="1600" alt="image" src="https://github.com/user-attachments/assets/43014029-b5a6-4464-8ab0-c6982e74af43" />

# MODEL GRAPH 
<img width="911" height="1600" alt="image" src="https://github.com/user-attachments/assets/ee776430-56af-43c2-a58f-0911650d767c" />

# MARK SPLITUP
<img width="1600" height="1344" alt="image" src="https://github.com/user-attachments/assets/30444276-ff81-4d75-9291-57f6e31a49eb" />

# RESULT
<img width="1600" height="702" alt="image" src="https://github.com/user-attachments/assets/e1cab3ab-b9f8-44c4-8a5b-0e94d33a489b" />
