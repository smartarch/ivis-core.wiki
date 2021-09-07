*Note: Predictions are currently an experimental feature.*

Predictions allow the user to make automatic forecasts of the signal sets data. We use statistical and machine learning methods to train a model which is then used to generate the predictions. We currently support the [ARIMA](#ARIMA) and [Neural networks](#Neural-Networks) models.

## Creating a new prediction model

1. Go to *Settings*.
2. Open *Signal Sets* settings.
3. Select a signal set for which to make predictions.
4. Click on the *Predictions* tab.
   * Note that the predictions are only available for time series data. Set the *Kind* to *Time series* in the signal set settings if the *Predictions* tab is not visible.
5. Create a new model using the *Add model* button and selecting the model class (*ARIMA* or *Neural network*).
6. Follow the instructions specific for the model class.

## ARIMA

*TODO*

## Neural Networks

The artificial neural networks are a popular machine learning tool for various applications. In IVIS, neural networks can be used to create predictions of multiple signals from the same signal set at the same time. See the more detailed documentation for the [Neural Networks](Neural-Networks).

## Signal sets with generated predictions

For each prediction model, several signal sets are created and the generated predictions are saved to them. 

The **_future** signal contains the most recent prediction. When new predictions are generated, the old data are deleted from this signal set and replaced by the new predictions.

The historical prediction data are kept in the **_1ahead** to **_***K***ahead** signal sets, where *K* is the number of predicted time steps. These signal sets can be used to compare the accuracy of the prediction models.
