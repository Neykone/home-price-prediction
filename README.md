# home-price-prediction

Project Report: Home Price Prediction
1. Notebook Overview
The Jupyter Notebook (homeprice.ipynb) demonstrates a complete machine learning workflow to predict real estate prices using a Linear Regression model. The process is divided into three main stages:

Data Exploration: The notebook uses pandas to load a dataset containing house sizes (HouseSize) and prices (HousePrice). It utilizes matplotlib to visualize a positive correlation between these two variables through a scatter plot.

Model Training: The data is split into training and testing sets (80% training, 20% testing) using train_test_split. A LinearRegression model from the sklearn library is then trained on the house sizes.

Visualization of Results: The notebook concludes with a final plot showing the "Actual Prices" versus the "Predicted Prices" (the red regression line), indicating how well the model fits the data.

2. Prediction Function
To utilize the trained model for individual queries, the following Python function was developed:

Python
def predict_price(house_size):
    # Prepare the input as a 2D array for the model
    size_2d = np.array([[house_size]])
    
    # Execute the prediction
    predicted_price = model.predict(size_2d)
    
    # Return the first element (the numerical value)
    return predicted_price[0]
3. Technical Details
Data Reshaping: The function uses np.array([[house_size]]) because Scikit-Learn models expect a 2D array (a matrix of rows and columns) rather than a single scalar value.

Array Indexing [0]: The predict() method always returns an array of results. Since we are only predicting the price for a single house, we use the index [0] to extract the pure numerical value from the array.

Units: Based on the notebook's axis labels, the output represents the house price in millions of dollars.
