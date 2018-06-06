# Objective: Modeling of lithium metal plating on ceramic separators to enable high energy density Li-ion batteries

## Project description:
Viola_Laplace is a repository for a finite element model of solid-state Li-ion cells. The model includes multiple coupled physics: lithium deposition, electrochemical driving forces and mechanical stress.  

## Problem Overview:
The use lithium as a negative electrode in Li-ion batteries is desirable for the development of high energy batteries.
Practical applications of Li metal anodes are hindered by cell shorting due to nonuniform Li deposition. Deposited lithium often exhibits ramified morphologies, commonly referred to as dendrites. As lithium is repeatedly plated on and stripped from substrates during charge/discharge, dendrites accumulate and eventually reach the cathode, causing the cell to short-circuit.
After the short develops, the heat released in exothermic reactions between the electrodes and the liquid organic electrolyte often induces fire and even explosions. 
With all-solid state batteries, the safety concern is addressed by replacing the flammable liquid electrolyte with a solid ceramic material. By physically occluding the dendrite path, solid electrolytes offer an opportunity to prevent destruction of the cell by shorting. 
Promising results have been obtained experimentally but high energy density solid-state batteries are still far from commercialization.
The project focuses on identifying the conditions that prevent dendrite penetration, particularly on understanding the role played by electrolyte properties in interaction with Li electro-deposition.

## Developer: Giovanna Bucci
## Advisor: W.Craig Carter

The model has three components:
1. Solve the Laplace equation in the solid electrolyte domain to determine the current density of Li plating. The boundary conditions at the cathode side can be chosen to be applied voltage or applied current density. At the anode a mixed (Robin) boundary condition is set. This is equivalent to a linearized Butler-Vomer equation and it allows to incorporate the effect interfacial (electrolyte/lithium) resistance.
Code: SolveLaplace2D_interfResist_applGradient.cc

2. Solve the growth of Li plating on the solid-electrolyte separator. Growth is limited to the Li-metal anode domain. The boundary nodes at the interface undergo a velocity field that it proportional to the local current density and to Li partial molar volume (i.e., volume per mole of lithium).
Code: 2D_laplaceEQgrowth.cc (as stand-alone), also included in MechanicalSolver_2D.cc

3. Solve the mechanical equilibrium of the entire system: Li-metal anode + solid-electrolyte separator. Lithium deposition and the creation of new volume of material needs to be accommodated by the deformation of the electrolyte. Also Li-metal will deform in response to the external constraints. The stress field is calculated in both anode and electrolyte domain.
Code: MechanicalSolver_2D.cc (main), PointHistory2D_mech.h and Material_NeoHook2D_mech.h (update gauss-point data such us stress), Parameters.cc (read input parameters), standard_tensors.h (tensor algebra operations).

The solutions are written in .vtk or .vtu files that can be opened with Paraview. 
The mesh is generated with external software and saved in gmsh format (.msh). 
(Dealii has built-in functions to write output and read-in meshes in various formats.) 

## Next development steps:
1. (Peter) Test the solution of the electric field (SolveLaplace2D_interfResist_applGradient.cc) with various inputs for interfacial resistance and replicate the results in the shared Results folder.
2. (Peter) Currently the growth model (2D_laplaceEQgrowth.cc) is written for a uniform boundary velocity (corresponding to uniform Li plating). We eventually want to have non-uniform plating (function of the y-coordinate). This can be done using one of the built-in functions of dealii (something that approximates the current density predicted by SolveLaplace2D_interfResist_applGradient.cc) or passing a map of boundary nodes and values.
3. (Giovanna - Done!) Write a Parameters.cc file for problem 1 so that we can avoid hard-coding parameters and mesh file names into SolveLaplace2D_interfResist_applGradient.cc
4. (Giovanna) Check the coupling between mechanical equilibrium and growth. We may need an intermediate step. Currently the growth implies a smoothing of the mesh which leads to unphysical internal strains. We will need to separate the re-meshing from the physical growth.
5. (Peter) Integrate the changes to the growth model (point 2) into the new mechanical solver (point 3).