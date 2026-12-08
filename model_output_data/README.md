# Model Output Data

**Note Output Data will often be too large to host on Github.** 

To access output data for this model, check the M@TE collection on NCI (http://dx.doi.org/10.25914/yrzp-g882), or refer to this model on the M@TE website (http://mate.science)


## Notes:
Outputs are in outputs/:

- model/: the final resistivity model in ohm.m (2.5 to 1280; air cells are 1e10). The full model with padding cells, for computing, is in .out (native WinGLink / RLM-3D) and .msh + .mod (UBC). A trimmed copy for viewing only is in _trimmed.vtk and _trimmed.xyzv: 17.1 x 17.1 km, to 20.4 km below the model top.
- responses/: predicted impedances with and without the distortion matrices, and the matrices themselves.
- misfit/: nRMS by iteration, site, frequency and component.
- figures/: depth slices, sections, and nRMS against iteration.

Positions are UTM zone 53 south, WGS84. The mesh is rotated 0.2 degrees anticlockwise and the model top is at +125 m.