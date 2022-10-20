A 3D Finite Difference space charge solver is optionally available in synergia3.

Let us remind ourselves that the Poisson Equation in 3D is : $\Delta{\phi} = -\rho / \epsilon_0$, where $\phi$ refers to the potential, $\rho$ refers to the space charge density and $\epsilon_0$ is a normalization factor. This is solver over the domain: $-L_x/L_y/L_z < x,y,z < L_x/L_y/L_z$; with dirichlet boundary conditions, 0 at all boundaries. 

Note that the scaled equation is implemented, as it reduces the condition number of the matrix, $scaling factor = area$ of unit $cell = 1/(L_x * L_y * L_z)$.
 
