# Chart Creation Guide

## Overview
This guide explains how to create standardized charts for fire engineering analysis. Each chart type includes required data formats, example code, and visual examples.

## Common Chart Styling
All charts use a consistent style defined in `constants.py`:


Create constants.py with the following

`font_name_light = 'Segoe UI Light'
font_name_normal = 'Segoe UI'
light_text_color = (0.59,0.56,0.56)
chart_config = {        
        "xtick.color": light_text_color,
        "ytick.color": light_text_color,
        "axes.titlecolor": light_text_color,
        "axes.labelcolor": light_text_color,
        "axes.edgecolor": light_text_color,
        "legend.labelcolor": light_text_color,
        "figure.figsize": [6, 4],
        'axes.grid': True,
        'grid.linewidth': '0.05',
        "grid.color": light_text_color
        }`

here are the Fire Dynamics brand shades of blue:
`brand_blues = {
    "light_blue": '#B5D8FE',
    "mid_blue": '#4798EA',
    "dark_blue": '#1A4A9C'
}`

when creating charts this line is used to pull in the chart configuration:
`    with plt.rc_context(chart_config):
        # rest of chart`

## 1. Heat Release Rate (HRR) Charts

### Required Data
- DataFrame containing:
  - Time column (seconds)
  - HRR column (kW)
- Maximum model HRR value
- Door opening/closing times
- Growth rate (optional)

### Example Implementation

python
import pandas as pd
import matplotlib.pyplot as plt
from constants import chart_config, growthRateObject
Prepare your data
data = {
'Time': [0, 60, 120, 180],
'HRR': [0, 100, 400, 900]
}
df = pd.DataFrame(data)
Create chart
with plt.rc_context(chart_config):
plt.plot(df['Time'], df['HRR'],
color='#4798EA', # Brand mid-blue
linewidth=0.75,
label='Recorded HRR')
# Add door opening line
plt.axvline(x=60, color='blue',
linestyle='--',
label='Flat Door Opens',
linewidth=0.75)
plt.xlabel('Time (Seconds)')
plt.ylabel('Heat Release Rate (kW)')
plt.legend()
plt.tight_layout()
plt.savefig('hrr_chart.png', dpi=1200)


### Example Output
![FS1_MOE_hrr_chart](https://github.com/user-attachments/assets/abcdded7-a498-42ee-b7e1-473691304d84)

## 2. Device (DEVC) Charts

### 2.1 Pressure Charts

#### Required Data
- DataFrame containing:
  - Time column (seconds)
  - Pressure column(s) (Pa)
- Door event timings
- Tenability limit (-60 Pa)

#### Example Implementation
python
Prepare pressure data
data = {
'Time': [0, 60, 120, 180],
'cc_pres': [-10, -30, -50, -40]
}
df = pd.DataFrame(data)
with plt.rc_context(chart_config):
plt.plot(df['Time'], df['cc_pres'],
label='Relative Pressure')
# Add tenability limit
plt.axhline(y=-60, color='r',
linestyle='--',
label="Tenability Limit")
plt.xlabel('Time (Seconds)')
plt.ylabel('Pressure (Pa)')
plt.legend()


#### Example Output
corridor visibility:

![FS1_MOE_devc_cc_vis__chart](https://github.com/user-attachments/assets/61a3469d-a417-4869-ae56-efd4a83969f0)

stair temperature:

![FS1_MOE_devc_stair_temp__chart](https://github.com/user-attachments/assets/f0ba0766-b62e-4c67-a527-78ab575dbe89)

stair visibility:

![FS1_MOE_devc_stair_vis__chart](https://github.com/user-attachments/assets/569c1b55-8dc5-46cb-b916-6ec73ece54af)

corridor pressure:

![FS1_MOE_devc_cc_pres__chart](https://github.com/user-attachments/assets/c1d3b4ea-7670-4de7-b0a9-f95f01c8f7e5)

corridor temperature:

![FS1_MOE_devc_cc_temp__chart](https://github.com/user-attachments/assets/58dae57a-0219-4dd5-bea3-df3c36feb11e)

corridor velocity:

![FS1_MOE_devc_cc_vel__chart](https://github.com/user-attachments/assets/9489b2de-6cc7-4cf5-ac58-5276b36bf0fe)


### 2.2 Temperature Charts (Firefighting Scenario)

#### Required Data
- DataFrame with temperature readings at different distances:
  - 2m readings
  - 4m readings
  - 15m readings (if applicable)
- Tenability limits for each distance:
  - 2m: 160°C
  - 4m: 120°C
  - 15m: 100°C

#### Example Implementation
python
Prepare temperature vs distance data
distances = [2, 4, 15]
temperatures = [140, 110, 80]
with plt.rc_context(chart_config):
plt.scatter(distances, temperatures,
label="Max Recorded Temperature")
# Add tenability limit lines
plt.hlines(y=160, xmin=2, xmax=4,
color='r', linestyles='--')
plt.hlines(y=120, xmin=4, xmax=15,
color='r', linestyles='--',
label="Tenability Limit")
plt.xlabel('Distance from Flat Door (m)')
plt.ylabel('Temperature (°C)')
plt.legend()

#### Example Output
![FS3_FSA_2_devc_cc_vel__chart](https://github.com/user-attachments/assets/412fbf6e-522f-495d-a24f-69dfd882045b)
![FS3_FSA_2_devc_cc_vis__chart](https://github.com/user-attachments/assets/5e36bb8b-27c4-4855-a9f6-49cfcffa1820)
![FS3_FSA_2_devc_stair_temp__chart](https://github.com/user-attachments/assets/983e2735-0895-49cf-904f-286523dd96bd)
![FS3_FSA_2_devc_stair_vis__chart](https://github.com/user-attachments/assets/2150d7b9-4c9b-41ab-88fd-eae0e793c8ff)
![FS3_FSA_2_devc_cc_FSA_temp_2m_chart](https://github.com/user-attachments/assets/84926543-331d-4b4c-b45f-fafb61f90f0f)
![FS3_FSA_2_devc_cc_FSA_vis__chart](https://github.com/user-attachments/assets/eb53b3fc-6de5-45d2-a412-284c8b8f7f52)
![FS3_FSA_2_devc_cc_pres__chart](https://github.com/user-attachments/assets/f487bef1-7087-41c6-bdff-db75292b92e4)
![FS3_FSA_2_devc_cc_temp__chart](https://github.com/user-attachments/assets/ec5b8e2a-db3e-4610-b603-b5124a2da1e6)

### 2.3 Visibility Charts

#### Required Data
- DataFrame containing:
  - Time column (seconds)
  - Visibility column(s) (m)
- Tenability limit (10m)

[Continue with implementation and example]

### 2.4 Velocity Charts

#### Required Data
- DataFrame containing:
  - Time column (seconds)
  - Velocity column(s) (m/s)
- Tenability limit (5 m/s)

[Continue with implementation and example]

## Tips for Chart Creation
1. Always use consistent styling from `chart_config`
2. Save charts at 1200 DPI for high resolution
3. Include door events where applicable
4. Add clear legends and axis labels
5. Use rolling averages for pressure measurements

## Common Issues and Solutions
[Add common issues users might encounter and their solutions]



