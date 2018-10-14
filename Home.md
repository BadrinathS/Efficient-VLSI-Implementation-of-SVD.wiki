Welcome to the Efficient-VLSI-Implementation-of-SVD wiki!

This project was about developing a SVD processor which can calculate SVD of a nxn matrix. The algorithm should be implemented on hardware and we have to take care of things like latency, memory management etc. 

The code uses CORDIC algorithm and its 2x2 SVD technique at first. CORDIC is standard rotation algorithm which is used to rotate a 2D vector by an angle theta using the operation like shifting and adding. 

The we scaled up the process by using Jacobian matrix and some element shifting (this was the most important step of the project according to me)

Later we performed various simulations on variety of matrices and monitor the errors and iterations.

Overall at the end we developed an algorithm which can evaluate SVD of a matrix with more than 99% accuracy.