# Data for "Multi-Agent Scientific Machine Learning for Real-Time Hole Cleaning Advisory"

Victor Anisi, Moaz Hiba and Mohamed Shafik Khaled

Department of Petroleum Engineering, Colorado School of Mines, Golden, CO 80401, USA

This repository holds the numerical results reported in the figures and tables of the paper. Each file in `data/` is written as comma-separated text and carries the number of the figure it belongs to, so that a figure can be redrawn or a result compared against another model. Figs. 1 and 2 are schematics and have no data.

## Files

| File in `data/` | Content |
|---|---|
| `Fig 03 cross-section solver against published solutions.csv` | Largest difference between the cross-section solver and each published or exact solution |
| `Fig 04 flow-loop comparison summary.csv` | Error of the steady bed of the transport model against 337 flow-loop measurements, in total and by data set |
| `Fig 05 cross-section cases.csv` | Mean and peak axial velocity of the four cross sections of the 8.5-in. hole at 450 gal/min |
| `Fig 06 cuttings transport ratio of the cross-section.csv` | Cuttings transport ratio and share of the suspended cuttings above the pipe center over flow rate, rotary speed and bed blockage |
| `Fig 06 sensitivity of the cross-section results to the grid.csv` | The same quantities on grids of 72 to 288 nodes |
| `Fig 07 suspended cuttings in the cross-section.csv` | The eight cross sections at 500 gal/min over the bed left by each rotary speed |
| `Fig 08 frictional pressure gradient of the cross-section.csv` | Frictional pressure gradient over flow rate, rotary speed and bed blockage |
| `Fig 08 frictional pressure gradient against bed blockage.csv` | Change of the gradient with bed blockage, relative to the annulus without a bed |
| `Fig 09 SPINN Model against transport model, fields.csv` | Difference between the two models in bed blockage and suspended cuttings concentration for the clean-up at 400 gal/min and 120 rev/min |
| `Fig 10 flow_rate clean-up series.csv`, `Fig 10 flow_rate summary.csv` | Hole cleaning efficiency, ECD at the bit, solids returns and bed of the lateral during circulation at four flow rates, from both models, with one summary row per flow rate |
| `Fig 11 rotary_speed clean-up series.csv`, `Fig 11 rotary_speed summary.csv` | The same for circulation at four rotary speeds |
| `Fig 12 rop clean-up series.csv`, `Fig 12 rop summary.csv` | The same for four rates of penetration while drilling |
| `Fig 13 residual state against rotary speed at 80 ft per hr.csv` | Least flow rate of the residual state, residual bed and ECD against rotary speed while drilling at 80 ft/hr |
| `Fig 14 advice against rate of penetration.csv` | Least flow rate of the residual state, residual bed and ECD by rate of penetration and rotary speed |
| `Fig 14 rate of penetration limit.csv` | Rate of penetration that the hole carries in the residual state, by flow rate and rotary speed |
| `Fig 15 candidate drilling practices at 80 ft per hr.csv` | The 88 candidate drilling practices with their bed, ECD and call |
| `Fig 16 candidate circulations before the trip.csv` | The 81 candidate circulations with their class, circulation required and largest ECD |
| `Fig 16 calls of the candidate circulations.csv` | Classes given by the SPINN Model against those of the transport model |
| `Fig 17 safety check counts.csv` | Forecasts confirmed, replaced and exempt in the safety check |
| `Fig 18 digital twin calibration of the flow.csv` | Calibration of the digital twin by set of sensors, circulation observed and estimated property |
| `Fig 19 calls with clean shakers.csv` | Confusion counts and scores of the returns alone and of the agents in the 821 cases with clean shakers |
| `Fig 19 probability by state of the hole.csv`, `Fig 19 reliability of the probability.csv` | Probability of a removable bed by state of the hole, and its reliability |
| `Fig 20 FORGE 16A drilling periods.csv`, `Fig 20 FORGE 16B drilling periods.csv` | Drilling periods of Utah FORGE wells 16A and 16B with the predicted bed and the residual bed of the practice |
| `Fig 20 FORGE judged trips.csv`, `Fig 20 FORGE wells 16A and 16B summary.csv` | Trips judged by the agents, and the summary of both wells |
| `Fig 21 virtual rig stand by stand.csv` | Ten stands drilled on the virtual rig with the practice in use and the recommended practice |
| `Fig 21 virtual rig circulation before the trip.csv` | Bed, ECD and solids returns during the circulation before the trip |
| `Fig 21 virtual rig summary.csv`, `Fig 21 virtual rig time to the trip.csv` | Circulation required and rig time to the trip |
| `Table base case and levels.csv` | Base case, levels of each parameter study and limits of the lateral |
| `Table clean-up summary of the three parameters.csv` | Summary of the twelve clean-ups of the flow rate, rotary speed and rate of penetration studies |

## Column names

The results are in field units. Columns that end in `transport` come from the transient drift-flux transport model, columns that end in `spinn` from the separable physics-informed neural network (SPINN Model), and columns that end in `team` give the value the agents report after the safety check.

| Name | Meaning |
|---|---|
| `q`, `gpm` | Flow rate, gal/min |
| `rpm` | Rotary speed, rev/min |
| `rop`, `fthr` | Rate of penetration, ft/hr |
| `ftmin` | Velocity, ft/min |
| `ppg` | Density, lbm/gal |
| `ecd` | Equivalent circulating density at the bit, lbm/gal |
| `spp` | Standpipe pressure, psi |
| `dpdz` | Frictional pressure gradient, psi/ft |
| `lbmin` | Solids returns, lbm/min |
| `bu` | Bottoms-up |
| `bb`, `frac` | Bed blockage as a fraction |
| `pct` | Percent |
| `pts` | Percentage points of bed blockage |
| `efficiency` | Hole cleaning efficiency, % |
| `wape`, `mae`, `rmse` | Weighted absolute percentage error, mean absolute error, root mean square error |
| `log10_d_in`, `ecc`, `log_mp` | Cuttings size, eccentricity and pressure factor estimated by the digital twin |

## Data from other sources

The drilling records of Utah FORGE wells 16A and 16B are public in the Geothermal Data Repository (McLennan et al., 2021, 2023). The Fig. 20 files contain the drilling periods taken from those records together with the predictions of the model.

The flow-loop measurements used in Fig. 4 are those of Iyoho (1980), Tomren et al. (1986) and Jalukar (1993). They belong to their authors and are not reproduced here. The Fig. 4 file gives the statistics of the comparison.

## Citation

Anisi, V., Hiba, M., Khaled, M.S. Multi-Agent Scientific Machine Learning for Real-Time Hole Cleaning Advisory. Manuscript submitted for publication.

Questions about the data can be raised through the Issues page of this repository.
