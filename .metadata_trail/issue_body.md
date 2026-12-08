### submitter ORCID (or name)

0000-0002-9738-7277

### slug

Kay-2022-Vulcan

### license

CC-BY-4.0

### alternative license URL

_No response_

### description

```text
This model shows how well the ground conducts electricity beneath the Vulcan iron-oxide copper-gold (IOCG) prospect, about 30 km north-east of Olympic Dam, South Australia, where the target rocks lie under about 850 m of sedimentary cover. It was made from magnetotelluric measurements at 98 sites on a 1 km grid, which use natural variations in the Earth's magnetic field to sense resistivity at depth. The model images the conductive cover, a low-resistivity zone beneath it, and a deeper, vertically extensive conductor. It is the "smooth" model of Kay et al. (2024).
```

### model category

inverse model

### model status

completed

### publication DOI

10.1080/08123985.2024.2378132

### title

Vulcan 2022 magnetotelluric survey, South Australia: smooth 3D electrical resistivity model

### contributing authors

```text
0000-0002-9738-7277
0000-0001-7106-0789
0000-0002-4159-5755
0000-0002-7743-7812
```

### abstract

```text
A three-dimensional electrical resistivity model of the Vulcan iron-oxide copper-gold (IOCG) prospect, about 30 km north-east of Olympic Dam, South Australia, from inversion of broadband magnetotelluric (MT) impedances at 98 sites on a 1 km grid. The inversion used the CGG RLM-3D code with a smoothness constraint, starting from a uniform 100 ohm.m half-space. The model images conductive sedimentary cover about 850 m thick, a low-resistivity zone beneath the cover, and a deeper, vertically extensive conductor. It is the "smooth" model of Kay et al. (2024). The companion "tear" model is Model 2 (10.25914/htcq-3537). The record holds the model, the data and settings it was computed from, and its responses and misfit. The inversion code is commercial and not included.
```

### scientific keywords

magnetotelluric, electrical resistivity, IOCG, Gawler Craton

### funder

```text
https://ror.org/04s1m4564
https://ror.org/0121cjp70, RD02-260
https://ror.org/04ry64d12, RD02-260
```

### model links

```text
http://doi.org/10.25914/arwp-q219
```

### include model inputs?

- [x] yes

### model input usage, a.k.a reproducibility

```text
The inversion was run with CGG RLM-3D V1.2.7 from Geotools 3.0.1. The code is commercial and not included, so reproducing the model needs a licence.

All inputs are in inputs/:
- EDI_input/: impedances for the 98 sites, as given to the inversion.
- EDI_used/ holds the same data with the error floors applied.
- sites.csv: site positions (UTM zone 53 south, metres).
- freq.dat: the 17 frequencies, 100 to 0.01 Hz.
- Vulcan_Default_start.out: start model, uniform 100 ohm.m, on the 75 x 75 x 164 mesh.
- Job_RLM3DMT_4_parameters.txt: every inversion setting.

To reproduce: load the start model and the EDI_input impedances, apply the settings in the parameters file, and run 40 iterations. Key settings are full impedance tensor with no tipper, error floors of 10 % on Zxx and Zyy and 2 % on Zxy and Zyx, a real 2 x 2 distortion matrix solved at each site, and resistivity bounds of 0.5 to 5000 ohm.m. The published run ended at nRMS 0.96.
```

### include model output?

- [x] yes

### model output notes

```text
Outputs are in outputs/:

- model/: the final resistivity model in ohm.m (2.5 to 1280; air cells are 1e10). The full model with padding cells, for computing, is in .out (native WinGLink / RLM-3D) and .msh + .mod (UBC). A trimmed copy for viewing only is in _trimmed.vtk and _trimmed.xyzv: 17.1 x 17.1 km, to 20.4 km below the model top.
- responses/: predicted impedances with and without the distortion matrices, and the matrices themselves.
- misfit/: nRMS by iteration, site, frequency and component.
- figures/: depth slices, sections, and nRMS against iteration.

Positions are UTM zone 53 south, WGS84. The mesh is rotated 0.2 degrees anticlockwise and the model top is at +125 m.
```

### model output size

90 Mb

### model embargo?

_No response_

### software DOI/URI

```text

```

### software name (e.g. Underworld, ASPECT, Badlands, OpenFOAM)

```text
RLM-3D
```

### software authors

```text
CGG (now Viridien)
```

### software source repository

```text

```

### software version used.

```text
1.2.7
```

### software & algorithm keywords

```text
RLM-3D, Geotools, magnetotelluric inversion, 3D inversion, smoothness-constrained inversion, regularised inversion, full impedance tensor, galvanic distortion correction
```

### computer URI/DOI

_No response_

### add landing page image

<img width="3457" height="2406" alt="Vulcan_CrossSections_MATE" src="https://github.com/user-attachments/assets/a301f093-73a8-4930-9d06-418edf2aa7a4" />
Comparison of smooth and tear-constrained 3D resistivity models showing improved resolution of basement structures and strong spatial agreement with gravity and drillhole constraints, highlighting a conductive pathway linked to the mineral system.

### add an animation

_No response_

### add a graphic abstract figure

<img width="2725" height="1262" alt="Vulcan_3D_perspective_smooth_model" src="https://github.com/user-attachments/assets/aec64cc9-1f78-4210-b796-c92df1d67ae1" />
3D perspective views of the smooth resistivity model, highlighting differences in basement structure. Clipped resistivity values (30–60 Ωm) emphasise the vertical conductive feature and haematite breccia zone.

### add a model setup figure

<img width="1814" height="508" alt="Model_Setup" src="https://github.com/user-attachments/assets/00659c0a-0d8e-42b8-bc97-e0bf0fe04fe0" />
Inversion mesh used for 3D MT modelling, including padding cells and a structural “tear” boundary at the base of the sedimentary cover. MT site locations are shown as black triangles; drillhole logs provide constraints on the tear depth. Mesh projection UTM Zone 54S.