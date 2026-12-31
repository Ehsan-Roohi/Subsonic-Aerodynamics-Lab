# Subsonic Aerodynamics Lab

A program for a course on low-speed aerodynamics. It runs in the browser. Every flow is computed on your own computer, and nothing is sent anywhere.

**Open it:** https://ehsan-roohi.github.io/Subsonic-Aerodynamics-Lab/

To use it without a connection, save `index.html` (one file, 1.4 MB) and open it with a double click.

## Chapters

| Part | Chapters | CFD |
|---|---|---|
| Basic laws | 1 Mass, momentum and drag; 2 Bernoulli and Pitot tube | 1 |
| Plane potential flow | 3 Stream function and potential; 4 Flow builder; 5 Cylinder and circulation | 5 |
| Airfoils | 6 Source panels; 7 Thin-airfoil theory; 8 Airfoil panels | 6, 7, 8 |
| Finite wings | 9 Vortex lines and downwash; 10 Lifting line; 11 Vortex lattice; 12 3-D panel method | 10, 11, 12 |
| Is it right? | 13 Verification | |

Every chapter has a lesson and questions with new numbers each time. Chapters 1 to 12 also have tasks that the program checks, and a page "Equations" with all relations of the calculation and the numbers of the case on the screen. "Report" prints a case, and "Copy link" gives an address that opens exactly the same case.

## CFD

Eight chapters have a switch "Theory / CFD". CFD solves the flow at low speed on a mesh round the body. In plane flow it runs without friction, laminar, or turbulent with the model of Spalart and Allmaras (1994). The cylinder also has a solver in time that shows the vortex street and the turning cylinder. In the three wing chapters CFD solves the flow in space round the whole wing, without friction: the wake leaves the trailing edge by itself and rolls up into the tip vortices. Choose a mesh and press "Run CFD"; a run takes some seconds, with the fine mesh of a wing about a minute.

## Limits

The potential-flow chapters treat air as incompressible and without friction. They give pressure, lift, moment and induced drag, but no friction drag, separation or stall. CFD adds these for plane flow; wings in space are computed without friction. The place where the boundary layer becomes turbulent is estimated or given by the user; the model does not predict it. Near stall and beyond, a steady plane computation is only a rough guide. The last chapter compares all solvers with exact solutions, with published numbers and with each other.

## Fonts

Source Sans 3 (Adobe) and a subset of STIX Math (STI Pub Companies), both under the SIL Open Font License 1.1. The texts of the licenses are in the folder `licenses` and at the end of `index.html`.
