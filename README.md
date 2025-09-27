# Overview
This MATLAB program demonstrates basic operations on continuous and discrete time signals, including addition, multiplication, time shifting, time folding (reversal), time scaling (compression and expansion for continuous), and amplitude scaling. It uses a switch statement to allow users to choose between continuous (case 1) and discrete (case 2) signals.

# Methodology
Sine waves are utilized as example signals. The program generates plots using `plot` for continuous signals and `stem` for discrete signals, arranged in subplots to match the provided example layouts. Energy and average power are calculated: for continuous signals via numerical integration over a finite interval (approximating average power as 0.5 for unit-amplitude sine), and for discrete signals using the sum and mean of squared values.

# Results
The operations illustrate key signal processing concepts. Addition combines amplitudes, multiplication modulates signals, shifting delays or advances in time, folding reverses the time axis, and scaling adjusts amplitude or time. Visualizations confirm the expected transformations as per the provided examples.

# Conclusion
The program effectively showcases fundamental signal processing techniques, providing a clear visual and numerical representation of signal manipulations, suitable for educational or analytical purposes.
