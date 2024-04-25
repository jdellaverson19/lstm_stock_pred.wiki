**Introduction**

Welcome to our LSTM-based Stock Predictor! This project aims to utilize Long Short-Term Memory (LSTM) networks to predict the closing price of a user-specified stock. With this tool, you can gain valuable insights into the future performance of your favorite stocks.

**Documentation**

### Architecture

Our predictor is built using a combination of Python and Keras libraries. The architecture consists of:

1. **Data Preprocessing**: We utilize the `pandas_datareader` library to fetch historical stock data from Yahoo Finance.
2. **Feature Engineering**: By filtering out irrelevant columns, we create a new dataframe containing only the 'Close' column, which serves as our target variable.
3. **Data Scaling**: Using `MinMaxScaler`, we scale the data to values between 0 and 1 to ensure that the model can effectively learn from the input features.
4. **LSTM Model**: We implement an LSTM network using Keras, consisting of multiple layers with varying numbers of units. The output layer is designed to predict the closing price of the stock.

### Training and Deployment

To train our model, we utilize a dataset containing historical stock data for various stocks. Our code can be easily extended to accommodate new stocks by modifying the `stock_list` variable and running the `makeModel` function accordingly.

Once trained, our model can be deployed to predict the closing price of a user-specified stock. The `predict` function takes in the stock ticker symbol as input and returns the predicted closing price for the next time step.

### Usage

To use our predictor, simply run the code with your desired stock ticker symbol as an argument. For example:
```python
stock_ticker = 'AAPL'
predicted_price = predict(stock_ticker)
print(f"The predicted closing price of {stock_ticker} is ${predicted_price:.2f}.")
```
This will output the predicted closing price for Apple (AAPL) stock.

### Limitations and Future Work

While our predictor demonstrates promising results, it has limitations:

* **Data quality**: The accuracy of our predictions relies heavily on the quality and quantity of available historical data.
* **Model complexity**: Our model is relatively simple, and future improvements can be made by exploring more advanced architectures or incorporating additional features.

We hope you enjoy using our LSTM-based Stock Predictor!