# Optical Amplifier (EDFA) Performance Analysis

## Aim: 
To study the gain and noise performance of an Erbium Doped Fiber Amplifier (EDFA) using Python simulation.

## Apparatus/Software Required:
	Python (NumPy) in Google Colab

## Theory:
	EDFA amplifies optical signals in the C band (1530–1565 nm) using stimulated emission.
	Gain depends on wavelength and pump power.
	Noise figure quantifies SNR degradation.

## Formulas:
## Key Equations
## 1. Gain
Amplifier gain:
G=P_out/P_in 

Gain in dB:
G_dB=10〖log⁡〗_10 (P_out/P_in )

________________________________________
## 2. ASE Power
P_ASE=2n_sp (G-1)hνB_o

where:
	n_sp= spontaneous emission factor 
	G= amplifier gain (linear) 
	h= Planck's constant 
	ν= optical frequency 
	B_o= optical bandwidth 
________________________________________
## 3. Noise Figure
Noise Factor:
F=(SNR_in)/(SNR_out )

For EDFA:
F=2n_sp  (G-1)/G

Noise Figure in dB:
NF=10〖log⁡〗_10 (F)

For high-gain EDFAs (G≫1):
NF≈10〖log⁡〗_10 (2n_sp)

Typical commercial EDFAs have:
NF≈4"-" 6" dB"

________________________________________
## Typical Practical Values
Parameter	Typical Value
Pump wavelength	980 nm / 1480 nm
Signal wavelength	1530–1565 nm
Peak gain	25–40 dB
Saturation output power	10–23 dBm
Noise figure	4–6 dB
Fiber length	5–20 m

## Sample Output
   	Graph: Gain spectrum curve peaking near 1550 nm.
<img width="528" height="388" alt="image" src="https://github.com/user-attachments/assets/15e6aaff-d3f3-42d1-aa76-66bb575b6c93" />
<img width="518" height="469" alt="image" src="https://github.com/user-attachments/assets/cce70c57-34f5-4634-a90e-df47c4e45b62" />
<img width="561" height="461" alt="image" src="https://github.com/user-attachments/assets/0f298da2-0dc1-43fd-bab6-0641a5210748" />

## Python Code
```
import numpy as np
import matplotlib.pyplot as plt

# Constants
h = 6.626e-34
c = 3e8
wavelength = 1550e-9
nu = c / wavelength

# Parameters
nsp = 1.2
B = 50e9
Pin = 1e-6

# 1. Gain vs Pump Power
pump_power = np.linspace(0.01, 0.2, 50)

G_linear = 1 + 50 * (pump_power / (pump_power + 0.05))
G_dB = 10 * np.log10(G_linear)

plt.figure()
plt.plot(pump_power, G_dB)
plt.xlabel("Pump Power (W)")
plt.ylabel("Gain (dB)")
plt.title("Gain vs Pump Power")
plt.grid()
plt.show()

# 2. EDFA Gain Spectrum
wavelength_nm = np.linspace(1525, 1565, 100)

G_spec = 30 * np.exp(-((wavelength_nm - 1535) / 10)**2)

plt.figure()
plt.plot(wavelength_nm, G_spec)
plt.xlabel("Wavelength (nm)")
plt.ylabel("Gain (dB)")
plt.title("EDFA Gain Spectrum")
plt.grid()
plt.show()

# 3. Noise Figure
F = 2 * nsp * (G_linear - 1) / G_linear
NF_dB = 10 * np.log10(F)

plt.figure()
plt.plot(G_dB, NF_dB)
plt.xlabel("Gain (dB)")
plt.ylabel("Noise Figure (dB)")
plt.title("Noise Figure vs Gain")
plt.grid()
plt.show()

# 4. ASE Power
P_ASE = 2 * nsp * (G_linear[-1] - 1) * h * nu * B

print("Maximum Gain =", round(G_dB[-1], 2), "dB")
print("Noise Figure =", round(NF_dB[-1], 2), "dB")
print("ASE Power =", "{:.3e}".format(P_ASE), "W")

```

## Tabulation

<img width="1280" height="392" alt="image" src="https://github.com/user-attachments/assets/983a343f-bb6e-4f7e-8729-68c208b5160d" />

## Output

<img width="990" height="1600" alt="image" src="https://github.com/user-attachments/assets/bdc4b325-38b0-4761-ba21-1c68e28094b6" />

<img width="1186" height="1600" alt="image" src="https://github.com/user-attachments/assets/c3cbe474-770b-4737-a563-7b81b727b39f" />


## Result
The EDFA performance was successfully simulated using Python, and its gain, noise figure, and ASE power were analyzed.
