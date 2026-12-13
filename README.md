Design and Performance Evaluation of a Point-to-Multipoint Wireless Communication System for Rural Connectivity in Nigeria Under Multipath Fading Conditions

Author: Alabi Saheed Abiola  
Institution: Faculty of Sciences, National Open University of Nigeria (NOUN)  
Supervisor: Mr. Amosu M. A.

Overview
Rural and underserved communities in Nigeria face infrastructure, cost, and terrain barriers to reliable broadband access. This research develops a MATLAB-based simulation framework for designing, evaluating, and recommending point-to-multipoint (PtMP) wireless communication configurations under multipath fading conditions.

Methodology & Simulation Setup
Simulation Platform:  MATLAB-based experimental modeling of PtMP wireless links.

Simulation Parameters
Parameter	Value
Simulation Platform: 	MATLAB R2017a
Communication Model	Point-to-Multipoint (PtMP) Wireless Communication System
Modulation Technique:	Binary Phase Shift Keying (BPSK)
Number of Transmitted Bits:	1,000,000
Signal-to-Noise Ratio (SNR) Range:	0–20 dB
SNR Increment:	2 dB
Channel Models: AWGN, Rayleigh Fading, Rician Fading
Diversity Techniques: Selection Combining (SC), Maximum Ratio Combining (MRC)
Antenna Configuration:	SISO and 2×2 MIMO (Alamouti STBC)
Rician K-Factor:	5 dB
Doppler Frequency:	100 Hz
Performance Metrics: Bit Error Rate (BER), Signal-to-Noise Ratio (SNR), Received Signal Strength (RSS), Coverage Classification
Simulation Approach: Monte Carlo-Based Statistical Simulation

  Key Findings & Conclusions
  
Channel & Fading Behavior: Simulated BPSK performance across AWGN, Rayleigh, and Rician fading channels (K = 5\text{dB}, Doppler frequency = 100\text {Hz} over 0\text{–}20\text{dB} SNR (2\text{dB}$ steps, 1,000,000 bits), confirming that higher distance, path loss, and multipath fading reduce RSS and increase BER.

RSS Coverage & Adaptive Recommendation: Classified coverage into Excellent, Good, Fair, and Poor regions based on RSS to guide adaptive link/receiver selection:
 Good coverage: Selection Combining (SC) improves reliability with low receiver complexity.
 
Fair coverage: Maximum Ratio Combining (MRC) achieves lower BER than SC via coherent multi-branch combining.

  Poor coverage: 2×2 MIMO (Alamouti STBC) delivers the lowest BER and the strongest multipath resilience.

Performance Ranking & Cost Efficiency: Established the overall performance hierarchy: 2×2 MIMO (Alamouti STBC) > MRC > SC > Conventional PtMP, showing that matching enhancement techniques to propagation conditions improves reliability while avoiding unnecessary deployment cost.



