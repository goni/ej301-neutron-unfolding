# EJ-301 neutron spectrometry

Numerical data for **Measurement of neutron energy spectra and fluence rates from AmBe, DD and DT sources with an EJ-301 liquid scintillator**, G. Oh et al.

| File | Contents |
| --- | --- |
| [Table 1](data/table1.csv) | Integrated neutron fluence rates, statistical uncertainties, main-peak centroids, integration limits and reference values |
| [Table 2](data/table2.csv) | Relative standard uncertainties in the integrated rates (%) |
| [Neutron spectra](data/spectra.csv) | Unfolded differential fluence rates and statistical uncertainties, Figs. 5–9 |
| [Pulse-height distributions](data/pulse_height.csv) | Background-subtracted measurements, statistical uncertainties, refolded distributions and residuals, Figs. 5–9 |
| [AmBe/ISO](data/ISO_ratio.csv) | Relative uncertainty contributions to the ratio of the measured AmBe rate to the midpoint of the ISO reference range (%) |
| [Low-energy DT component](data/DT_component.csv) | Rates from 2.525 to 4.50 MeV and fractions of the rates from 2.525 to 16 MeV |

## Reading the tables

The five measurements correspond to AmBe (Fig. 5), DD at 2.8 and 3.2 MeV (Figs. 6 and 7), and DT at 14.8 and 14.6 MeV (Figs. 8 and 9). Angles are relative to the deuteron beam and do not apply to AmBe. Blank entries indicate a quantity that is not applicable or a reference that was not available. The three methods use the same measured data.

- **Table 1.** Fluence rates are in cm⁻² s⁻¹. The rate and centroid windows are listed separately. The DT rates include the low-energy component. The two AmBe bounds correspond to ISO angular factors of 1.041 and 1.046 at 90°, not a statistical interval. The MCNP rates at 0° use the long-counter normalization, with a 3% uncertainty common to all bins of each reference spectrum. There is no separate MCNP prediction at 60°.
- **Table 2.** The four systematic columns cover light-output resolution, gamma-ray leakage, the neutron–proton elastic scattering cross section and the DAQ recording fraction. Totals combine the listed terms in quadrature before rounding. A value of 0.0 corresponds to a dash in Table 2. The separate transport-model comparison is not included.
- **Spectra.** Multiply each density (cm⁻² s⁻¹ MeV⁻¹) by its bin width (MeV) and sum for one measurement and one method to obtain the integrated rate. DD and DT bins were combined for display after computing the peak centroids. The tabulated spectra do not include the external ISO or MCNP curves.
- **Pulse heights.** Rates are in s⁻¹ MeVee⁻¹. Residuals are measured minus refolded rates. Negative background-subtracted values are retained.
- **Uncertainties.** Pointwise statistical uncertainties are sample standard deviations from 512 pseudoexperiments. The integrated statistical uncertainty was evaluated from the individual integrals, not by adding bin uncertainties in quadrature. The DT fractions are percentages, with uncertainties in percentage points.
