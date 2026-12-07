---
layout: project
title: MAE 2210 Automobile Air-Conditioning System
description: Homework 11. Redesign automobile air-conditioning system to use R-1234yf instead of R-134a
featured: false   # change to true to always show this project on your home page
image: /assets/images/R1234yf-sat-table--50to50.png
---

| State | Phase | Pressure (bar) | Temperature (°C) | Enthalpy (kJ/kg) |
|:---:|:---|---:|---:|---:|
| 1 | Saturated vapor | 3.73 | 5 | 366.52 |
| 2s | Saturated mixture | 13.02 | 50 | 388.58 |
| 2 | Superheated vapor | 13.02 | 53.12 | 395.93 |
| 3 | Saturated liquid | 13.02 | 50 | 269.85 |
| 4 | Saturated mixture | 3.73 | 5 | 269.85 |

| Property | Value |
|:---|---:|:---|
| Compressor inlet entropy, s1 (kJ/(kg·K))| 1.5987 |
| Compressor inlet specific volume, v1 (m³/kg)| 0.0482 |
| Isentropic outlet quality, x2s | 0.9722 |
| Expansion valve outlet quality, x4 | 0.3959 |

The following table compares the original R-134a system
with the redesigned R-1234yf system.

| Performance Parameter | R-134a | R-1234yf | Change |
|:---|---:|---:|---:|
| Evaporator pressure (bar) | 3.626 | 3.73 | +2.87% |
| Condenser pressure (bar) | 13.189 | 13.02 | -1.28% |
| Pressure ratio | 3.64 | 3.491 | -4.09% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | +33.65% |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | + 33.65% |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.93 | +38.33% |
| Compressor power (kW) | 1.79 | 1.9784 | +10.50% |
| Cooling COP | 3.63 | 3.2855 | -9.48% |
| Condenser heat rejection (kW) | 8.29 | 8.4784 | +2.27% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.6673 | +14.52% |
| Required compressor displacement | Baseline | 1.145 × baseline | +14.50% |
