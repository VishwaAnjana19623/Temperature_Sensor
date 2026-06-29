# NTC Thermistor Calibration & Characterization

Welcome! This repository houses the data, scripts, and results from my project focused on calibrating and characterizing a standard 2-pin NTC thermistor. The goal was to move beyond the datasheet and verify how the sensor actually performs in a real-world water bath setup.

## 📊 Overview of Results

I’ve broken down the performance of the sensor into three main areas:

* **Sensitivity ($\beta$):** I calculated a Beta value of approximately **4950 K**. This confirms the sensor is highly responsive to temperature shifts, making it great for sensitive applications.
* **Static Calibration:** By using a 4th-degree polynomial model, I was able to map resistance values directly to temperature. The model is quite reliable, with an **$R^2$ of 0.990** and an RMSE of **$\pm 1.50^\circ\text{C}$**. Testing confirmed that the model is solid and not overfitted.
* **Dynamic Response:** To see how fast the sensor reacts, I put it through a thermal shock test ($0^\circ\text{C} \to 80^\circ\text{C}$). It has a time constant ($\tau$) of **6.25 seconds**, meaning it takes about **31 seconds** to fully settle. It’s perfect for monitoring steady temperatures, but not for catching super-fast thermal spikes.

## 🛠️ How I Approached This

To ensure the data was accurate, I used a high-precision reference thermometer alongside an Arduino-based voltage divider circuit. To keep things fair, I averaged the data across both heating and cooling cycles to cancel out any hysteresis.

The analysis was done in Python, utilizing:
- **Pandas/Scikit-Learn:** For regression and polynomial transformation.
- **Scipy:** For fitting the exponential curve to find the time constant.

## 📁 Repository Layout

- `/data`: The raw voltage and resistance logs.
- `/scripts`: The Python code used for the math and plotting.
- `/plots`: Visualizations of the calibration curves and residuals.

## 🚀 Getting Started

If you want to run the analysis yourself, first make sure you have the necessary libraries installed:

```bash
pip install pandas numpy matplotlib scikit-learn scipy
