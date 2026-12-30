# Estimating the Hubble Constant from Type Ia Supernovae

**Independent research project | Python · Observational cosmology · Supernova data analysis**

## Project overview

This project uses Type Ia supernova observations from the Pantheon+SH0ES compilation to investigate the expansion rate of the universe. The broader research examines estimates of the Hubble constant ($H_0$) and the matter density parameter ($\Omega_m$), using both a low-redshift approximation and a flat $\Lambda$CDM luminosity-distance model.

The associated independent manuscript is titled *Estimating the Hubble Constant from SH0ES-Calibrated Type Ia Supernovae and Constraining Omegam with Pantheon+*. It is currently unpublished.

## Dataset

The analysis uses the Pantheon+SH0ES Type Ia supernova data, including redshifts, standardized distance moduli, and diagonal distance-modulus uncertainties.

Two samples were considered in the broader project:

- **Low-redshift sample:** 630 observations with $0.01 \leq z \leq 0.1$.
- **Full sample:** 1,701 observations spanning approximately $0.001 \leq z \leq 2.26$.

The relevant catalogue columns include `zHD`, `MU_SH0ES`, and `MU_SH0ES_ERR_DIAG`.

## Methods

The broader research project includes the following analyses:

1. **Low-redshift Hubble relation:** A linear luminosity-distance approximation was fitted to the 630-observation low-redshift sample.
2. **Flat $\Lambda$CDM model:** The FLRW luminosity-distance relation was implemented to examine the full sample and jointly fit $H_0$ and $\Omega_m$.
3. **Nonlinear least-squares fitting:** `scipy.optimize.curve_fit` was used to estimate model parameters.
4. **Markov Chain Monte Carlo:** An MCMC analysis was implemented with `emcee` to examine the joint posterior distributions and parameter degeneracy.
5. **Uncertainty considerations:** The analysis considered the implications of using diagonal uncertainties rather than the full Pantheon+ covariance matrix.

## Results

The curve-fitting analyses gave the following estimates:

| Sample and model | Parameter | Estimate |
|---|---|---:|
| Low-redshift linear fit | $H_0$ | $71.09 \pm 0.28$ km/s/Mpc |
| Full-sample flat $\Lambda$CDM fit | $H_0$ | $72.97 \pm 0.26$ km/s/Mpc |
| Full-sample flat $\Lambda$CDM fit | $\Omega_m$ | $0.351 \pm 0.019$ |

The MCMC analysis produced much broader posterior intervals: $H_0 = 70.36^{+13.37}_{-13.77}$ km/s/Mpc and $\Omega_m = 0.318^{+0.190}_{-0.187}$. These broad intervals illustrate the joint parameter degeneracy and the difference between local curve-fit uncertainties and the broader posterior constraints.

These results are conditional on the modelling choices and uncertainty treatment described below. They should be interpreted as consistency checks within this analysis, not as independent measurements of the Hubble constant.

## Limitations

A major limitation is that the fitting and likelihood calculations use diagonal measurement uncertainties rather than the full Pantheon+ covariance matrix. The full covariance includes correlations between measurements and systematic effects; omitting those correlations can affect parameter estimates and uncertainty intervals.

The low-redshift analysis also uses a linear approximation, while the full-sample analysis depends on the assumptions of the flat $\Lambda$CDM model. The MCMC results further show that $H_0$ and $\Omega_m$ are not independently constrained by the full-sample fit under the adopted setup.

## Repository contents

The current repository contains the low-redshift fitting implementation:

- `hubble_fit.py` — loads the local dataset, selects observations with $z \leq 0.1$, fits the low-redshift Hubble relation using `curve_fit`, and generates a plot.
- `Pantheon+SH0ES.dat` — the dataset file used by the script.
- `requirements.txt` — Python package requirements.

The full-sample FLRW fitting and MCMC analyses are part of the broader research project; they are not currently represented as separate runnable scripts in this repository.

## Running the code

Install the required packages and run:

```bash
pip install -r requirements.txt
python3 hubble_fit.py
```

The script saves the resulting figure as `local_H0_fit.png` in the same directory.

## Tools

Python, NumPy, pandas, SciPy, Matplotlib, and `emcee`.

---

*This is an independently conducted research project. The associated manuscript is unpublished.*
