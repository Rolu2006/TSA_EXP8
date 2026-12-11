# Ex.No: 08     MOVINTG AVERAGE MODEL AND EXPONENTIAL SMOOTHING
### Date: 11-12-2026


### AIM:
To implement Moving Average Model and Exponential smoothing Using Python.
### ALGORITHM:
1. Import necessary libraries
2. Read the electricity time series data from a CSV file,Display the shape and the first 20 rows of
the dataset
3. Set the figure size for plots
4. Suppress warnings
5. Plot the first 50 values of the 'Value' column
6. Perform rolling average transformation with a window size of 5
7. Display the first 10 values of the rolling mean
8. Perform rolling average transformation with a window size of 10
9. Create a new figure for plotting,Plot the original data and fitted value
10. Show the plot
11. Also perform exponential smoothing and plot the graph
### PROGRAM:
```

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import warnings
from statsmodels.tsa.holtwinters import ExponentialSmoothing

warnings.filterwarnings("ignore")

# Read CSV
df = pd.read_csv(r"airline(1).csv")

print("SHAPE OF DATASET:")
print(df.shape)

print("\nGIVEN DATA:")
print(df.head())

print("\nCOLUMN NAMES:")
print(df.columns)

# Data preprocessing
df["Airline passengers carried"] = (
    df["Airline passengers carried"]
    .astype(str)
    .str.replace(",", "", regex=False)
    .str.strip()
)

df["Airline passengers carried"] = pd.to_numeric(
    df["Airline passengers carried"], errors="coerce"
)

df["Year"] = pd.to_numeric(df["Year"], errors="coerce")

df = df.dropna(
    subset=["Year", "Airline passengers carried"]
)

# Create yearly passenger data
df = df.groupby("Year")["Airline passengers carried"].sum().reset_index()

df = df.sort_values("Year")

# Select passenger column
data = df["Airline passengers carried"].reset_index(drop=True)

plt.rcParams["figure.figsize"] = (12,5)

# First 50 values
plt.figure()
plt.plot(data.head(50))
plt.title("Airline Passengers Data")
plt.xlabel("Observation")
plt.ylabel("Airline Passengers Carried")
plt.show()

# Moving Average - Window 5
rolling_mean_5 = data.rolling(window=5).mean()

print("\nFIRST 10 VALUES OF ROLLING MEAN (WINDOW 5):")
print(rolling_mean_5.head(10))

# Moving Average - Window 10
rolling_mean_10 = data.rolling(window=10).mean()

# Plot Original and Moving Average
plt.figure()
plt.plot(data, label="Original Data")
plt.plot(rolling_mean_10, label="Moving Average")
plt.title("Moving Average")
plt.xlabel("Observation")
plt.ylabel("Airline Passengers Carried")
plt.legend()
plt.show()

# Check sufficient observations
if len(data) >= 10:

    # Exponential Smoothing
    model = ExponentialSmoothing(
        data,
        trend=None,
        seasonal=None
    )

    fit = model.fit()
    exp_smooth = fit.fittedvalues

    print("\nEXPONENTIAL SMOOTHING VALUES:")
    print(exp_smooth.head(10))

    # Plot Exponential Smoothing
    plt.figure()
    plt.plot(data, label="Original Data")
    plt.plot(exp_smooth, label="Exponential Smoothing")
    plt.title("Exponential Smoothing")
    plt.xlabel("Observation")
    plt.ylabel("Airline Passengers Carried")
    plt.legend()
    plt.show()

else:
    print("\nINSUFFICIENT DATA FOR MOVING AVERAGE AND EXPONENTIAL SMOOTHING")
    print("More yearly observations are required.")
```
### OUTPUT:

Moving Average
<img width="962" height="582" alt="image" src="https://github.com/user-attachments/assets/24d542d5-b163-40eb-8554-7cfacd9b806c" />

Plot Transform Dataset
<img width="1170" height="587" alt="image" src="https://github.com/user-attachments/assets/40717474-b573-4ead-9b5c-cd3646b76b66" />


Exponential Smoothing

<img width="972" height="572" alt="image" src="https://github.com/user-attachments/assets/4ab4c32e-109b-4724-acd1-170762a3e05a" />


### RESULT:
Thus we have successfully implemented the Moving Average Model and Exponential smoothing using python.
