# ASR-Plotter
Absolute stability region (ASR) plotting code (Python) for various single-step numerical integration methods using the Dahlquist test equation. Please see READ ME file for citations.

This code is adapted from code that produced figure 2.28 in 
_Figures from Modeling and Analysis Principles for Chemical and Biological Engineers, 200
2nd Edition_ by Michael D. Graham and
James B. Rawlings. The code is available here: [Code for Figure 2.28](https://sites.engineering.ucsb.edu/~jbraw/principles/fig-html/ch2/fig-2-28.html)

The adapted code plots the ASRs using stability polynomials associated with solutions to the Dahlquist test equation for Euler's method, Backwards Euler's method, Heun's method, 2nd and 3rd order Taylor series methods, and fourth order Runge-Kutta (RK4) method. It also finds the imaginary stability interval for each method. 
