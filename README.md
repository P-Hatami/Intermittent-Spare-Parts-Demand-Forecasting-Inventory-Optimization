# Intermittent Spare Parts Demand Forecasting & Inventory Optimization

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Forecasting](https://img.shields.io/badge/TimeSeries-StatsForecast%20%7C%20LightGBM-red.svg)]()
[![Domain](https://img.shields.io/badge/Domain-Supply_Chain-brown.svg)]()

## Overview
Medical and dental equipment have long operational lifespans (10–15 years), resulting in **intermittent and lumpy spare parts demand**—long stretches of zero orders followed by sudden spikes. Standard time-series models (ARIMA, Prophet) fail under high sparsity, leading to either costly overstocking or critical stockouts at regional service centers.

This repository delivers a probabilistic forecasting and **Safety Stock Optimization** engine tailored for global medical equipment after-sales networks.

## Key Engineering & Mathematical Highlights
- **Demand Classification (Syntetos-Boylan):** Automatically segments SKUs into *Smooth, Erratic, Intermittent,* and *Lumpy* based on Average Inter-Demand Interval (**ADI**) and Squared Coefficient of Variation ($CV^2$).
- **Specialized Intermittent Models:** Benchmarks **Croston’s Method**, **SBA (Syntetos-Boylan Approximation)**, and **TSB (Teunter-Syntetos-Babai)** against **Global Quantile Regression (LightGBM)** using `statsforecast`.
- **Probabilistic Inventory Optimization:** Translates forecasted demand distributions (90th/95th/99th quantiles) into optimal **Reorder Points (ROP)** and **Safety Stock** levels via the **Newsvendor** framework, balancing holding costs against service-level agreements (SLAs).

## Dataset
- **Benchmark Data:** Public sparse retail/supply-chain demand datasets (e.g., [M5 Forecasting](https://www.kaggle.com/c/m5-forecasting-accuracy) intermittent SKU subset or simulated multi-warehouse spare parts orders with lead-time variability).

## Evaluation Metrics
- **Point & Intermittent Accuracy:** Mean Absolute Scaled Error (**MASE**), Root Mean Squared Scaled Error (**RMSSE**), and Periods-In-Stock (PIS).
- **Probabilistic Calibration:** **Pinball Loss** (Quantile Loss) across target service levels.
- **Business KPIs:** Achieved **Fill Rate / Cycle Service Level (CSL)** vs. Total Inventory Holding Cost.

## Repository Structure
```text
├── classification/     # ADI / CV² SKU segmentation (Syntetos-Boylan matrix)
├── models/             # Croston, SBA, TSB, and Quantile LightGBM pipelines
├── inventory/          # Safety stock, Reorder Point, and Newsvendor simulator
├── evaluation/         # MASE, Pinball Loss, and Fill-Rate trade-off curves
└── notebooks/          # SKU segmentation visuals and inventory simulation results
Roadmap[ ] Implement Syntetos-Boylan (ADI / $CV^2$) SKU classification module[ ] Benchmark Croston, SBA, and TSB baselines on intermittent SKUs[ ] Train Global Quantile LightGBM model with lead-time and installed-base features[ ] Build inventory policy simulator comparing Fill Rate vs. Holding Cost[ ] Create executive trade-off curve (Service Level vs. Capital Tied in Stock)
