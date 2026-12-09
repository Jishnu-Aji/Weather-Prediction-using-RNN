
# Weather Prediction using RNN

## Project Overview

This project implements a Recurrent Neural Network (RNN) to predict future weather conditions using historical weather data.

The model uses previous weather observations to predict the next day's mean temperature. It is developed using Python and TensorFlow.

## Dataset

- Dataset: Historical Weather Dataset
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

## Project Workflow

### 1. Data Loading

- Loaded the historical weather dataset using Pandas.
- Inspected the dataset shape, columns, and missing values.

### 2. Data Preprocessing

- Converted the date column into datetime format.
- Removed duplicate records.
- Sorted records chronologically.
- Handled missing values using time-based interpolation.
- Excluded the Snow Depth feature.
- Selected eight weather features for model training.

### 3. Data Scaling

- Applied MinMaxScaler to normalize the weather features.
- Fitted the scalers using training data only.
- Applied the same scaling to testing data.

### 4. Sequence Creation

- Used the previous 7 days of weather observations as input.
- Created sequences suitable for RNN training.
- Used the next day's mean temperature as the prediction target.

### 5. Train-Test Split

The dataset was divided chronologically:

- Training Data: 80%
- Testing Data: 20%

### 6. RNN Model Development

Built a Simple Recurrent Neural Network using TensorFlow and Keras.

#### Model Architecture

| Layer | Configuration |
|---|---|
| SimpleRNN | 64 units, return sequences |
| Dropout | 0.2 |
| SimpleRNN | 32 units |
| Dense | 16 units, ReLU |
| Output Dense | 1 unit |

#### Model Configuration

- Optimizer: Adam
- Loss Function: Mean Squared Error
- Evaluation Metrics: MAE
- Epochs: Up to 30
- Batch Size: 32
- Early Stopping: Enabled

### 7. Model Training

- Trained the RNN using historical weather sequences.
- Used validation data to monitor model performance.
- Applied EarlyStopping to prevent unnecessary training.

### 8. Model Evaluation

Evaluated the model using Mean Squared Error (MSE) and Mean Absolute Error (MAE).

## Model Results

| Evaluation Metric | Result |
|---|---:|
| Mean Squared Error (MSE) | 1.7107 |
| Mean Absolute Error (MAE) | 1.0167 °C |

The model achieved an average absolute prediction error of approximately 1.02°C.

## Visualizations

### Actual vs Predicted Temperature

The graph compares actual mean temperatures with the RNN model's predicted temperatures for the first 200 test observations.

![Actual vs Predicted Temperature](actual_vs_predicted.png)

### Training and Validation Loss

This graph shows the training and validation loss during the model training process.

![Training and Validation Loss](training_validation_loss.png)

## Project Structure

```text
Weather-Prediction-using-RNN/
│
├── weather_prediction_using_rnn.ipynb
├── actual_vs_predicted.png
├── training_validation_loss.png
└── README.md
```

## How to Run the Project

### Using Google Colab

1. Clone or download this repository.
2. Open `weather_prediction_using_rnn.ipynb` in Google Colab.
3. Download the historical weather dataset from the source below.
4. Upload the dataset when prompted by the notebook.
5. Run the notebook cells sequentially.
6. Observe the model training, evaluation metrics, and prediction visualizations.

### Dataset Source

[Historical Weather Dataset - Google Drive](https://drive.google.com/file/d/1mRTi_ZiuFinPnqHpm_XFFuGUdjnY87Hq/view?usp=sharing)

## Conclusion

This project demonstrates the application of Recurrent Neural Networks for time-series weather prediction.

By learning patterns from historical weather observations, the model can predict the next day's mean temperature. The results demonstrate how deep learning techniques can be applied to historical weather data.

