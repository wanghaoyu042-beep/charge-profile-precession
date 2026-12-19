[README.md](https://github.com/user-attachments/files/36581420/README.md)
# Periapsis precession and the radial distribution of charge in a regular black hole

Haoyu Wang and Chen Wu • Replication package 1.0.0

The package contains all input parameters, six Python modules, three vector figures, the LaTeX frequency table and 17 reference CSV tables with 178 data rows. A reader can check the tables using the Python standard library. The full calculation uses the four packages in requirements.txt. It requires no input catalogues, credentials or instrument data.

## Quick start

Run the following commands from the extracted folder. The reference environment used CPython 3.12.16 on Linux. The pinned scientific libraries were mpmath 1.3.0, NumPy 2.3.5, SciPy 1.17.0 and Matplotlib 3.10.8.

~~~sh
python validate.py
python -m pip install -r requirements.txt
python run_all.py
~~~

The first command checks the distributed files. The last command rebuilds every result in a fresh run-* directory and compares all CSV fields and the generated LaTeX table with the reference set. It also verifies the presence of all three PDFs. The directory name is printed at startup. Existing figures and reference values are preserved. To avoid altering an existing Python environment, the installation and full run can be carried out in a virtual environment.

The scripts are executed as separate processes to isolate precision settings and quadrature caches. Completed runs contain data/, figures/, frequency_table.tex and copies of the scripts in src/. The comparison uses numerical tolerances. PDF metadata and font subsets may differ between installations. The code specifies figure labels, axes, styles and line data.

## Reading the data

Lengths use the mass scale w as the unit unless the name says over_M. Here w is the Gaussian mass-profile width, mu is M/w, and charge or Q_over_sqrt_theta in the original benchmark files means Q/w. The dimensionless charge Q_over_M in the exterior extension means Q/M. The particle specific charge is epsilon. The material normalization changes to keep the ADM mass M fixed as the field self-energy changes. Each physical endpoint has a conserved static source.

The advance is the accumulated azimuth in degrees per radial cycle minus 360 degrees, retaining all full revolutions. A negative value indicates retrograde precession. Columns with the suffix deg contain degrees. The software stores unscaled residuals. The printed second table multiplies selected residuals by 1,000 or 1,000,000 for readability. Blank fields indicate an inapplicable quantity. NA denotes loss of the comparison orbit.

T_G measures the change on charging the Gaussian background. S compares Gaussian and RN spacetimes at fixed M, Q and particle charge. D_phi compares the Gaussian and Coulomb potentials in the same Gaussian metric. delta_width_deg is the change produced by increasing the charge width by 1 percent while fixing M, Q and w. field_step_deg and metric_step_deg split that change by varying the potential first. metric_first_deg and field_after_metric_deg give the reverse order.

## Map between the article and the files

| Article item | Files under data/ | Generator under src/ |
|---|---|---|
| Source identities, pressure zeros and Fig. 1 | source_residuals.csv, source_diagnostics.csv | source_and_width.py |
| Table 1 and Fig. 2, panels (a) and (b) | fixed_constants.csv, crossing_controls.csv | charged_orbits.py, matched_comparisons.py |
| Table 2 and Fig. 2(c) | fixed_exterior_apses.csv, exterior_controls.csv | charged_orbits.py, matched_comparisons.py |
| Baseline angular-momentum, mass and probe-charge scans | mass_and_angular_momentum_scans.csv, specific_charge_scan.csv | charged_orbits.py |
| Horizons, photon sphere and independent orbit checks | horizons_and_photon_sphere.csv, checks.csv | charged_orbits.py |
| Table 3 and Fig. 3 | exterior_separatrices.csv, exterior_separatrix_scan.csv | matched_comparisons.py |
| Table 4 and both orders of the width split | charge_width_response.csv, width_separatrices.csv | source_and_width.py |
| Table 5, charge limits and exterior orbital frequencies | horizon_limits.csv, exterior_frequencies.csv | exterior_frequencies.py, format_table.py |
| Appendix A, independent action derivatives at both widths | action_check.csv | action_check.py |

The horizon-crossing benchmarks hold E and ell fixed. Exterior pairs fix the two areal turning radii and refit E and ell for each configuration. The brackets in the scripts select the particular radial branches reported in the manuscript. Other parameter choices need their own admissibility and root checks.

## Frequency diagnostics

For Table 5, r_a/M = 24 and d_RN = 0.0001. Each pair (Q/M, epsilon) has its own RN critical radius. Both Gaussian models in a row use the same r_p/M. The two widths correspond to lam = 1 and 1.01. The columns Qext_over_M and r_ext_over_M solve the double-horizon conditions for each lam. All other horizon radii refer to the charge selected for that row.

ratio1 and ratio2 are Omega_phi/Omega_r. delta_ratio equals delta_width_deg divided by 360. T1_over_M and T2_over_M give asymptotic coordinate-time periods. fr1_Hz, fphi1_Hz, fr2_Hz and fphi2_Hz are in cycles per second for a redshifted mass of one million solar masses. delta_2fphi_Hz is twice the azimuthal frequency shift in hertz. The conversion uses 4.925490947 microseconds for the solar mass in time units.

The radial-action calculation starts at the tabulated 17-significant-digit radii. It refits both integrals and differentiates the action at 70 digits, solving both roots again for each perturbation. The reported derivative discrepancies refer to direct quadratures on these identical intervals. Small differences from the full internal-precision reference orbit can be caused by rounding the periapsis before differentiation. A first comparison at the rounded radii checks the derivative identities, and validate.py checks agreement with the table at the reported scale.

These are conservative orbital diagnostics. The package supplies no waveform model, instrument noise curve or forecast of a detection probability. The 10^-5 illustrative mass ratio does not enter the test-body frequency calculation.
