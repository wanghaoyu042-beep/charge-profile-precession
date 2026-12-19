[Uploading README.md…]()
# Periapsis precession and the radial distribution of charge in a regular black hole

**Haoyu Wang and Chen Wu** · Replication package **1.0.0**

[Open the versioned ZIP on GitHub](https://github.com/wanghaoyu042-beep/charge-profile-precession/blob/02c39c69e76ffe842840c752cdf607349506845d/Charge_Profile_Reproducibility_v1.0.0.zip) and choose **Download raw file**. Extract `Charge_Profile_Reproducibility_v1.0.0.zip` into a new folder. If you used **Code → Download ZIP**, extract the outer GitHub archive first, then extract the versioned ZIP inside it.

**Run all commands from the folder containing `validate.py` and `run_all.py`.** The package includes 17 CSV files with 178 data rows, three vector figures, the LaTeX source for Table 5 and six calculation and plotting modules. All inputs are included.

## Check the reported results

This check uses only the Python standard library.

~~~sh
python validate.py
~~~

A successful check prints `PASS`. It checks the table and row counts, source equations, orbit comparisons, horizon conditions, both decompositions of the charge-width response and 16 radial-action tests. It also checks for the three PDF files.

## Reproduce all tables and figures

Use a Python 3.12 environment. A virtual environment keeps these dependencies separate from other projects.

~~~sh
python -m pip install -r requirements.txt
python run_all.py
~~~

The reference run used CPython 3.12.16 on Linux with mpmath 1.3.0, NumPy 2.3.5, SciPy 1.17.0 and Matplotlib 3.10.8. On Windows, `py -3.12` can be used in place of `python` if the Python launcher is installed.

Each run creates a new `run-*` directory and prints its location. The scripts run in separate processes to isolate numerical precision and quadrature settings. The original reference files remain unchanged. The script compares each generated CSV field with the reference value using the tolerances in `validate.py`, compares the text of `frequency_table.tex` and checks that the three figures are present. The last line of a successful run reads `Complete. Reference files are unchanged.`

## Two results to check first

For the neutral probe with `w/M = 0.5`, `Q/M = 0.25` and turning radii `(4.5M, 24M)`, look at the row with `epsilon = 0` in `data/exterior_controls.csv`. All angles below are in degrees per radial cycle.

| Quantity | CSV column | Value |
|---|---|---:|
| Change when the Gaussian background is charged | `T_G_deg` | −81.331193 |
| Difference from classical Reissner–Nordström (RN) at the same mass and charge | `S_deg` | −0.0010944534 |

For the charged probe with `epsilon = +0.5` and `d = 0.0001`, the RN residual is −21.04872 degrees in `exterior_separatrix_scan.csv`. A separate calculation in `charge_width_response.csv` gives +0.01482943 degrees when the charge width increases by 1% at fixed mass, total charge, mass width and turning radii. Section VIII.D discusses the distinction between these comparisons.

## Guide to the article

| Article item | Reference files in `data/` | Scripts in `src/` |
|---|---|---|
| Fig. 1 and source consistency checks | `source_residuals.csv`, `source_diagnostics.csv` | `source_and_width.py` |
| Table 1 and the orbits in Fig. 2(a) | `fixed_constants.csv`, `crossing_controls.csv` | `charged_orbits.py`, `matched_comparisons.py` |
| Table 2 and exterior baselines | `fixed_exterior_apses.csv`, `exterior_controls.csv` | `charged_orbits.py`, `matched_comparisons.py` |
| Fig. 2(b,c) and scans in mass and angular momentum | `specific_charge_scan.csv`, `mass_and_angular_momentum_scans.csv` | `charged_orbits.py` |
| Horizons, photon sphere and independent orbit checks | `horizons_and_photon_sphere.csv`, `checks.csv` | `charged_orbits.py` |
| Table 3, Fig. 3 and the separatrix comparison in Sec. VIII.D | `exterior_separatrices.csv`, `exterior_separatrix_scan.csv` | `matched_comparisons.py` |
| Table 4 and the charge-width comparison in Sec. VIII.D | `charge_width_response.csv`, `width_separatrices.csv` | `source_and_width.py` |
| Table 5, charge limits and exterior frequencies | `horizon_limits.csv`, `exterior_frequencies.csv` | `exterior_frequencies.py`, `format_table.py` |
| Appendix A, action derivatives at both widths | `action_check.csv` | `action_check.py` |

## Units and matching

- The mass width `w` is the length unit unless the name specifies `over_M`. The parameter `mu` is `M/w`. In the original benchmark tables, `charge` and `Q_over_sqrt_theta` denote `Q/w`. The frequency tables use `Q_over_M` for `Q/M`. The particle's specific charge is `epsilon`.
- For horizon-crossing cycles, the specific energy and angular momentum are fixed. Exterior comparisons fix both areal turning radii and refit the integrals of motion in each model. The root brackets select the orbital branches used in the article.
- The advance is the accumulated azimuth minus 360 degrees per radial cycle, retaining complete revolutions. Negative values denote retrograde precession. The CSV files report angles in degrees without the scale factors used in Table 2. Blank fields denote inapplicable quantities. `NA` denotes the loss of a comparison orbit.
- `D_phi_deg` measures the effect of replacing the Coulomb potential with the Gaussian potential in the same Gaussian metric. `delta_width_deg` measures the effect of increasing the charge width by 1% while keeping the ADM mass, total charge and mass width fixed. In the width table, `field_step_deg` and `metric_step_deg` give the potential-first decomposition. `metric_first_deg` and `field_after_metric_deg` reverse that order.

## Frequency diagnostics

Table 5 fixes `r_a/M = 24` and `d_RN = 0.0001`. Each pair of charge ratio and particle charge has its own RN critical radius. Both charge widths in a row use the same periapsis. The width ratio `lam` takes the values 1 and 1.01. The columns `Qext_over_M` and `r_ext_over_M` solve the double-horizon conditions at the indicated width.

The columns `ratio1` and `ratio2` give the azimuthal-to-radial frequency ratio. Their difference `delta_ratio` equals `delta_width_deg` divided by 360. The columns `T1_over_M` and `T2_over_M` give coordinate-time radial periods. Frequencies in columns ending in `_Hz` use a redshifted mass of one million solar masses with 4.925490947 microseconds per solar mass. Table 5 displays the radial frequency and twice the azimuthal frequency in mHz. These are conservative orbital diagnostics. A detectability forecast would also require a waveform and an instrument noise model.

The action check uses the tabulated 17-significant-digit radii. It fits both integrals of motion and differentiates the action at 70-digit precision, solving for both roots after each perturbation. The direct quadratures use the same rounded intervals so the comparison measures the derivative error separately from the effect of rounding the periapsis.

## Citation and file identity

H. Wang and C. Wu, *Periapsis precession and the radial distribution of charge in a regular black hole. Data and software*, version 1.0.0 (2026), [GitHub snapshot 02c39c6](https://github.com/wanghaoyu042-beep/charge-profile-precession/tree/02c39c69e76ffe842840c752cdf607349506845d). The ZIP includes `CITATION.cff`.

SHA-256 of the inner `Charge_Profile_Reproducibility_v1.0.0.zip`

~~~text
5438c406d725aaeaa884704d616579b2236f5817981d1c7d4910b753598b763c
~~~
