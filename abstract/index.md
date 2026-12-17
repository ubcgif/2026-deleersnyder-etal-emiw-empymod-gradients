---
title: 'Bringing gradients to empymod: new opportunities for horizontally layered electromagnetic inversion'
abstract: |
  The goal of our work is to implement derivatives and thus enable faster inversions with empymod. Empymod is an open-source, full-3D electromagnetic modeler for 1D vertical transverse isotropy (VTI) media, implemented in Python and published in 2017 [@werthmuller2017geo]. It simulates 3D fields for 1D VTI models, including capabilities for (complex) conductivities, electric permittivities, and magnetic permeabilities. It returns the 3D Green's function for the complete field, so without diffusive or quasi-static approximations, for arbitrary electric or magnetic source and receiver positions and orientations.

  The work we present extends current forward-modelling capabilities to include analytical gradients, which will greatly speed up gradient-based inversion schemes and sensitivity analyses that currently rely on numerical differentiation. At the stage of writing, we have derived and implemented the gradients with respect to an isotropic conductivity model. Many more gradients could and will be derived and implemented: with respect to the anisotropy factor, depths, or even the location and tilt of the sources and receivers. We look forward to a discussion with the EM community to help prioritize the developments.

  We will present the most recent capabilities of empymod, including the ability to compute gradients, and show how to combine them with the inversion capabilities of SimPEG, an open-source Python package for geophysical simulations and parameter estimations [@cockett2015]. We demonstrate how further modularization of the open-source projects can benefit the EM community [@werthmuller2026modularity].
---
