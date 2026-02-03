# Data-Driven Energy Auditing for Photovoltaic Systems using LSTM Autoencoder

> **Abstract.**	Performance	bottlenecks	in	photovoltaic	(PV)	systems,	primarily	stemming from	suboptimal	component	sizing,	frequently	suppress	the	overall	energy	yield	by	10%	to	30%.	Speci ically,	imbalances	in	the panel-to-battery	capacity	ratio	act	as	critical	choke	points,	an	issue	compounded	by	secondary	factors	like	module	degradation	and	soiling,	resulting	in	a	quanti iable	daily	energy	waste	of	1.5-2.5	kWh.	This	paper	proposes	a	data driven	energy	auditing	model	engineered	not	only	to	diagnose	these	inef iciencies	but	to	 provide	actionable	verdicts	on	corrective	measures.	The	model	utilizes	an	LSTM Autoencoder	to	learn	the	optimal	operational	signature	of	a	well-conigured	and	healthy	system	from	historical	data.	By	characterizing	the	speci ic	pattern	of	deviation	from	this benchmark,	the	model	can	infer	the	root	cause,	translating	the	anomaly	into	a	clear recommendation:	whether	to	augment	solar	panel	capacity,	expand	battery	storage,	or adjust	energy	consumption	patterns.	These	targeted	interventions	are	projected	to	enhance	the	annual	energy	yield	by	up	to	15%.	This	approach	transforms	the	system	from	a	passive	monitor	into	a	prescriptive	decision-support	tool	that	guides	owners	toward	strategic	upgrades	for	optimal	energy	ef iciency	and	return	on	investment.

---


# Input Data 
Each PV system dataset contains synchronized time-series measurements:

* Solar Production (actual PV output generated from Rammang-Rammang and Takalar, South Sulawesi, Indonesia)
* Optimum Production (theoretical maximum under irradiance)
* Load Consumption
* Battery Charge / Discharge Power

### 1. Sampling Interval
Every 5 minutes.

### 2. Windowing 
96 timesteps per sequence (24 hours).

### 3. Input Shape 
```
(96 timesteps, 4 features)
```

---

# Method Overview

### 1. Preprocessing
* Remove invalid values
* Interpolate missing points
* Normalize optimum production per day
* Standardize all features
* Segment into daily sequences

### 2. Model Architecture

**Encoder:**
* LSTM (64 units)
* LSTM (32 units) → latent vector

**Decoder:**
* LSTM (32 units)
* LSTM (64 units)

**Other settings:**
* Activation: *tanh*
* Dropout: 0.2
* Loss: Mean Squared Error (MSE)
* Optimizer: Adam

### 3. Training Strategy
* Train only on data assumed to represent normal operation
* Early stopping using validation loss
* Typical training: ~100 epochs

### 4. Anomaly Detection
Reconstruction Error: 
 ![Reconstruction Error Formula](image.png)
Threshold: 
![Threshold Formula](image-1.png)
With the logic: 
```
if E_i > τ 
  Anomaly
```

--- 
# Model Output
* Reconstruction error per day
* Binary anomaly flag
* Visualization of:
    * Actual vs reconstructed signals
    * Error distribution
    * Threshold line

Based on anomaly patterns, the system can suggest:
* Increase battery capacity and/or charging rate
* Shift loads to a certain period (e.g. midday, etc)
* Add flexible loads
* Reconsider PV array size
* Investigate degradation or soiling

---

# Tech Stack

* Python
* PyTorch or TensorFlow/Keras
* NumPy
* Pandas
* Matplotlib
* Scikit-learn

### How to Run:
1. Install Dependencies
``` 
pip install numpy pandas matplotlib scikit-learn torch tensorflow
```
2. Open Notebook 
```
jupyter notebook v3_PROYEK_ICESD_2025.ipynb
```
3. Run All Cells Sequentially
---
This project implements **a data-driven energy auditing model for photovoltaic (PV)** systems using an **LSTM Autoencoder** to automatically detect performance bottlenecks, efficiency losses, and operational anomalies.

The model learns normal daily operating patterns of PV generation, battery behavior, and load consumption, then identifies deviations using reconstruction error. Detected anomalies are translated into prescriptive insights, such as recommending battery resizing, load shifting, or system reconfiguration.

This work is **under review** in ICESD 2025 with the title: *A Data-Driven Energy Auditing Model for PV Systems: Diagnosing Performance Bottlenecks and Efficiency Losses with LSTM Autoencoders.* 
