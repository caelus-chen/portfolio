---
layout: project
title: MAE 2210 Automobile Air-Conditioning System
description: Homework 11. Redesign automobile air-conditioning system to use R-1234yf instead of R-134a
featured: false   # change to true to always show this project on your home page
image: /assets/images/System-sequence-graph.png
---
<br>
**Handwritten calculations and process**

![Process and Calculations page 1](/assets/images/HW11-pg1.jpeg)

![Process and Calculations page 2](/assets/images/HW11-pg2.jpeg)

<br>
**R-1234yf state tables**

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

<br>
**Comparison table**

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

**A brief engineering discussion of the changes required to convert the system**<br><br>
Changing the refrigerant from R-134a to R-1234yf affects the thermodynamic performance of the refrigeration cycle, even though the cooling capacity and operating temperatures remain unchanged. R-1234yf has a lower refrigeration effect per unit mass, which causes the required refrigerant mass flow rate to increas to maintain the same cooling capacity. The compressor inlet volumetric flow rate also increases by approximately 14.50%. Assuming the compressor operates at the same rotational speed and volumetric efficiency, its displacement must increase by the same percentage to accommodate the additional refrigerant volume. Therefore, the original compressor may require modifications to operate effectively with R-1234yf. Additionally, compressor power increases by approximately 10.52%, while the cooling COP decreases by approximately 9.49%. The condenser must also reject approximately 2.27% more heat. The expansion valve may also need to be redesigned because R-1234yf has different pressure and enthalpy characteristics. The valve must regulate refrigerant flow appropriately to maintain the required evaporator conditions and cooling capacity. So although both systems provide the same cooling capacity at the same saturation temperatures, their operating characteristics differ.