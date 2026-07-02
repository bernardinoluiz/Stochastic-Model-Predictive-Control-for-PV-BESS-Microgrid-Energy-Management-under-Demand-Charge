# Stochastic Model Predictive Control (SMPC) for Energy Management Systems

## Project Description

This repository contains the MATLAB/Simulink simulation datasets for implementing a Stochastic Model Predictive Control (SMPC) system. The main objective is the optimization and economic dispatch of microgrids or campus energy systems, integrating photovoltaic (PV) generation, battery energy storage systems (BESS), and probabilistic load and generation forecasts.

The system architecture is divided into historical data processing, 24-hour forecast framing, stochastic forecasting of load and solar irradiation, and the central MPC optimization interface.

## System Structure (Simulink)

The Simulink model is segmented into four main functional blocks:

### 1. Data Framing for a 24h-forecast

Module responsible for formatting and injecting the 24-hour horizon forecast vectors into the system. It includes:

* **Time and Calendar Variables:** Sine and cosine signals for the time of day and day of the week, along with workday identification.
* **Forecasted Weather Data:** Atmospheric pressure, temperature, relative humidity, precipitation, and cloud cover.
* **Stochastic PV Generation:** Conversion of shortwave solar irradiation to power (W), with probabilistic scenarios based on percentiles (Lo 90, 50, Hi 90) to represent generation uncertainty.

### 2. Historical Data (Sensor Data and Lookup Tables)

Processing of historical data at a 15-minute resolution (and 10-second load data).

* **Calendar Data & Meteo Data:** 1-D Lookup Tables that extract historical weather and calendar conditions.
* **PV Panel Physical Modeling:** Calculation of the photovoltaic system efficiency based on nominal parameters (445W at STC, temperature coefficients, and 95% inverter efficiency).
* **Load Data:** Reading of the total electrical load with support for multiple sampling rates ($f_s = 10s$ and $f_s = 15min$).

### 3. Load Forecast

Probabilistic forecasting module that receives historical inputs (sensors) and 24-hour forecast variables. It outputs projected consumption profiles under different confidence levels (50th Percentile, Hi 90, Lo 90), which are required for uncertainty mitigation in robust optimization.

### 4. Stochastic Model Predictive Control (SMPC Interface)

The core of the system. This block executes the MPC interface function (`fcn_MPC_Interface`) with the following parameters:

* **Inputs:** Battery State of Charge (measured SOC), load and PV generation forecast vectors (stochastic confidence intervals), historical peak demand data, and the current step.
* **Outputs:** Power reference for the battery (`P_ref_batt`), optimization solver status, and internal penalty variables related to peak demand and tracking errors.

## Data File Structure (`.mat`)

The files in the repository root contain the essential datasets (dataframes) to feed the Simulink Lookup Tables:

* `df_full_load_X.mat`: Consolidated historical data (calendar and weather sensors).
* `df_full_load_fcst.mat`: Matrices containing the weather and calendar variables corresponding to the future horizon forecasts.
* `df_kw_162_15min_30d_sim.mat`: Load consumption time series, aggregated at a 15-minute resolution for a 30-day simulation period.
* `df_kw_162_10s_30d_sim.mat`: High-resolution (10-second) load data for transient analysis or local dispatch validation.
* `prob_solar_irradiation_90p.mat`: Probabilistic shortwave solar irradiation data, containing the percentile bands used to calculate the stochastic interval of photovoltaic generation.

## Requirements

To properly run the simulations in this repository, the environment must have:

* **MATLAB & Simulink** (An appropriate version for integration with external optimization solvers is recommended).
* Optimization packages compatible with the internal MPC formulation (e.g., YALMIP and associated solvers, depending on the `fcn_MPC_Interface` configuration).
