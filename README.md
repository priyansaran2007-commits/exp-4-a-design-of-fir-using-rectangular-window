# FIR-FILTER-DESIGN
# EXP 4 A: 
Design-of-FIR-Digital-Filter-using-Rectangular-Window

# AIM 1:  
To perform Design-of-LOWPASS FIR-Digital-Filter-using-Rectangular-Window using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
clear; close;

N = 21; wc = %pi / 2; alpha = (N - 1) / 2;

hd = zeros(1, N); for n = 0 : N-1 if n == alpha then hd(n+1) = wc / %pi; else hd(n+1) = sin(wc * (n - alpha)) / (%pi * (n - alpha)); end end

w = ones(1, N);

h = hd .* w;

[H, w_freq] = frmag(h, 256);

figure; subplot(2, 1, 1); plot2d3(0:N-1, h); plot(0:N-1, h, 'ro'); xtitle('Impulse Response', 'n', 'h(n)'); xgrid(1);

subplot(2, 1, 2); H_dB = 20 * log10(H); plot(w_freq, H_dB); xtitle('Magnitude Response', 'Normalized Frequency', 'Magnitude (dB)'); xgrid(1);uency Response of FIR LPF using Rectangular Window');

#CALCULATIONS :

<img width="814" height="1280" alt="image" src="https://github.com/user-attachments/assets/e77a7886-b0fb-4ee7-afe2-b4a8531f8477" />
<img width="1280" height="794" alt="image" src="https://github.com/user-attachments/assets/317f823b-99c2-4c0b-8ab9-5d533ae6b59a" />



# OUTPUT: 
<img width="1774" height="887" alt="image" src="https://github.com/user-attachments/assets/b85bbc15-73cb-4728-9acb-46bfe7b102e4" />



# RESULT: 

Thus design of low pass FIR digital filter using-Rectangular-Window waveforms were plotted and output was verified.

