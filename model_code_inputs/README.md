# Model Code & Inputs

## Notes:
The inversion was run with CGG RLM-3D V1.2.7 from Geotools 3.0.1. The code is commercial and not included, so reproducing the model needs a licence.

All inputs are in inputs/:
- EDI_input/: impedances for the 98 sites, as given to the inversion.
- EDI_used/ holds the same data with the error floors applied.
- sites.csv: site positions (UTM zone 53 south, metres).
- freq.dat: the 17 frequencies, 100 to 0.01 Hz.
- Vulcan_Default_start.out: start model, uniform 100 ohm.m, on the 75 x 75 x 164 mesh.
- Job_RLM3DMT_4_parameters.txt: every inversion setting.

To reproduce: load the start model and the EDI_input impedances, apply the settings in the parameters file, and run 40 iterations. Key settings are full impedance tensor with no tipper, error floors of 10 % on Zxx and Zyy and 2 % on Zxy and Zyx, a real 2 x 2 distortion matrix solved at each site, and resistivity bounds of 0.5 to 5000 ohm.m. The published run ended at nRMS 0.96.