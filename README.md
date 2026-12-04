# Machine Learning Screening of MOFs for CO₂ Capture, with a Vacuum-Swing Energy Check

A four-week project that screens 76,149 metal–organic frameworks for post-combustion CO₂ capture with a four-descriptor machine-learning model, carries the top ten through Langmuir isotherm fitting, and estimates the electrical energy of a vacuum-swing process in Aspen Plus. The aim is not to find "the best MOF" but to test whether a meaningful shortlist survives contact with process energy.

**Main finding.** The machine-learning ranking is a usable *shortlist generator* and not a *capacity predictor*: R² = 0.671 against an information ceiling of 0.707 set by label noise, top-5% recall 0.612, but a mean absolute error of 0.242 mol kg⁻¹ against a median uptake of 0.33. When the shortlist is carried into the process calculation, 69% of the electrical demand turns out to be independent of the framework, because it is set by the capture ratio and the compression target rather than by the material. In other words, a better framework reduces the amount of sorbent you need — it does not remove the compressor from the flowsheet.

## Key results

| Quantity | Value |
|---|---|
| Corpus | 137,652 raw records → 133,461 parsed → **76,149** unique frameworks |
| Target | CO₂ uptake at **0.1 bar**, 298 K (a real grid point, not interpolated) |
| Best model | **XGBoost**, test R² = **0.671**, CV R² = 0.667 ± 0.010, MAE = **0.242** mol kg⁻¹ |
| Information ceiling | **0.707** (variance decomposition over duplicate literature entries) |
| Ranking quality | top-5% recall **0.612** (random = 0.050), top-10% recall 0.655 |
| Top framework | **Cu-QLAYK**, WC = **1.469** mol kg⁻¹ at p_des = **0.07 bar** |
| Energy | **208 kWh t⁻¹** = **0.750 GJ t⁻¹** electrical (vacuum + 150 bar compression + blower) |
| vs amine scrubbing | ≈ **1.9×** lower primary energy than 3.5 GJ t⁻¹ MEA reboiler duty, at an assumed 0.40 conversion |
| Sorbent inventory | **15,464 kg per tonne CO₂ per cycle** (median of the shortlist: ≈20,700 kg) |

![Energy–capacity trade-off](results/tradeoff_plot.png)

*Working capacity against total electrical energy for the nine frameworks, traced through six desorption pressures. The horizontal lines are the 1.0 and 2.0 mol kg⁻¹ targets.*

## Method in five lines

1. **Data** — MOFX-DB per-structure JSON (137,652 files) parsed to 133,461 isotherm rows; 23 columns; cleaned on monotonicity across four pressure pairs, SA > 0, PLD ≥ 3 Å, 0 < q ≤ 15 mol kg⁻¹; one record per `mofkey` → 76,149 rows.
2. **Features** — `pld`, `void_fraction`, `sa_m2g`, `sa_m2cm3`; density recovered from the identity ρ = SA(m² cm⁻³) / SA(m² g⁻¹). Linear, random forest and XGBoost; 80/20 random split (60,919 / 15,230).
3. **Metrics** — R², MAE and top-k recall, the last because screening cares about finding the tail, not about average error.
4. **Isotherms** — single-site Langmuir fit per framework to measured points; working capacity = q(0.15 bar) − q(p_des) at six desorption pressures.
5. **Energy** — Aspen Plus, Peng–Robinson: four-stage vacuum pump with intercooling, five-stage compression to 150 bar, single-stage flue-gas blower. 1 t h⁻¹ CO₂ basis, so kW ≡ kWh t⁻¹.

## Reproduce

```bash
pip install -r requirements.txt        # or: conda env create -f environment.yml
```

1. Download the MOFX-DB per-structure JSON set — see [`data/README.md`](data/README.md). It is not redistributed here.
2. Run `notebooks/01_data_cleaning.ipynb` → `mof_dataset.csv` (133,461 × 23).
3. Run `notebooks/02_machine_learning.ipynb` → `model_results.csv`, parity plots, SHAP, `top20_ranked_mofs.csv`.
4. Run `notebooks/03_working_capacity_energy.ipynb` → `working_capacity.csv`, `week3_ranking.csv`, trade-off plots. This notebook reads the Aspen duties from `aspen/aspen_energy.csv`; the `.bkp` flowsheet requires Aspen Plus V14 (see [`aspen/README.md`](aspen/README.md)).

The notebooks are written to run top to bottom with relative paths (`../results/`, `../data/`). Random seeds are fixed (`SEED = 42`).

## Limitations

Simulated labels for hypothetical frameworks; dry gas only (no H₂O, no N₂); pure-CO₂ desorption with no purity or recovery check; working capacity is an equilibrium difference, not a cyclic productivity; 0.01–0.03 bar values are Langmuir extrapolations below the lowest measured point (0.05 bar); descriptors are geometric only, so the screen is blind to metal identity and binding chemistry; the process model is three isolated units with assumed efficiencies. This is a screening-level estimate, not a plant design. Full discussion in `report/`.

## References

- Moosavi, S. M. et al. MOFX-DB: an online database of computational adsorption data for nanoporous materials. *J. Chem. Eng. Data* **2023**.
- Boyd, P. G. et al. Data-driven design of metal–organic frameworks for wet flue gas CO₂ capture. *Nature* **2019**, 576, 253–256.
- Rochelle, G. T. Amine scrubbing for CO₂ capture. *Science* **2009**, 325, 1652–1654.
- Farmahini, A. et al. Do adsorbent screening metrics predict process performance? *Energy Environ. Sci.* **2020**.
- Wilmer, C. E. et al. Large-scale screening of hypothetical metal–organic frameworks. *Nature Chem.* **2012**, 4, 83–89.

Full list (20 entries) in the report.

## Author

Fatima Saleem — Chemical Engineer, University of Engineering and Technology, New Campus, Lahore.
Code released under the MIT licence; data belongs to its original providers and is not redistributed.



