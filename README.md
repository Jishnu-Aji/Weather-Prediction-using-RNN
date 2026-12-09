
# Weather Prediction using RNN

## Project Overview

This project uses a Recurrent Neural Network (RNN) to predict future weather conditions using historical weather data.

The model is developed using Python and TensorFlow. It analyzes previous weather observations and predicts the next day's mean temperature.

## Dataset

- Source: Historical Weather Dataset
- Date Range: 1979–2020
- Total Records: 15,341
- Input Features: 8
- Sequence Length: 7 days
- Target Variable: Mean Temperature

### Features Used

1. Cloud Cover
2. Sunshine
3. Global Radiation
4. Maximum Temperature
5. Mean Temperature
6. Minimum Temperature
7. Precipitation
8. Pressure

The Snow Depth feature was excluded because it contained a large number of missing values.

## Technologies Used

- Python
- Google Colab
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Model Architecture

The project uses a Simple Recurrent Neural Network with the following architecture:

- SimpleRNN Layer: 64 units
- Dropout Layer: 0.2
- SimpleRNN Layer: 32 units
- Dense Layer: 16 units with ReLU activation
- Output Layer: 1 unit

Optimizer: Adam

Loss Function: Mean Squared Error (MSE)

Evaluation Metrics:
- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)

## Data Preprocessing

- Converted date values into datetime format.
- Removed duplicate records.
- Handled missing values using time-based interpolation.
- Excluded the Snow Depth feature.
- Applied MinMaxScaler normalization.
- Split the dataset chronologically into 80% training data and 20% testing data.
- Created sequences using the previous 7 days of weather observations.

## Model Evaluation

The trained model achieved the following results:

| Metric | Result |
|---|---:|
| Mean Squared Error (MSE) | 1.7107 |
| Mean Absolute Error (MAE) | 1.0167 |

The MAE indicates that the model's predicted mean temperature differs from the actual temperature by approximately 1.02°C on average.

## Results

### Actual vs Predicted Temperature

![Actual vs Predicted Temperature](outputs/actual_vs_predicted.png)

### Training and Validation Loss

![Training and Validation Loss](outputs/training_validation_loss.png)

## Project Structure

```text
Weather-Prediction-using-RNN/
│
├── weather_prediction_using_rnn.ipynb
├── outputs/
│   ├── actual_vs_predicted.png
│   └── training_validation_loss.png
│
└── README.md
```

## How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/Jishnu-Aji/Weather-Prediction-using-RNN.git
   ```

2. Open the notebook:

   `weather_prediction_using_rnn.ipynb`

3. Upload the historical weather dataset to Google Colab.

4. Run the notebook cells sequentially to preprocess the data, train the RNN model, and evaluate predictions.

## Conclusion

This project demonstrates how Recurrent Neural Networks can be applied to time-series weather prediction. The model learns patterns from historical weather observations and predicts the next day's mean temperature.


