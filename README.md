1. Problem Statement

    Banks lose customers (churn), which affects revenue.
    The goal of this project is to predict whether a customer will leave the bank using an Artificial Neural Network model.

2. Dataset

    Source: (Kaggle)
    Features: Age, Balance, Geography, Gender, Credit Score, etc.
    Target: Churn (0 = Stay, 1 = Leave)

3. import libraries
4. upload file to google.colab

5. Data preprocessing

   * Data cleaning (handling missing values)
   * Encoding categorical data (Gender, Geography)
    
     1. Gender :-  I used Label encoding for gender.
     2. Geography :- I used CoulmnTransformer for OneHotEncoding for Geography
   
    * Dividing the data between Dependendent and independent variables using iloc, selecting all the rows and removing unwanted columns.
    * After, I performed split the data for training and testing.
    * Feature Scaling for Rescal the data for better accuracy.

 6. Building an ANN

    I used a feedforward Artificial Neural Network with:
         Input layer (based on number of features)
    * Initialzing the ANN.
    * Adding an hidden layers.(learn the simple patterns)
    * Adding an second hidden layer.(learn the simple and complex patterns)
        Hidden layers (e.g., 2 layers with ReLU activation)
    * Adding an output layer.
      Output layer (Sigmoid for binary classification)

 8. Training an ANN
    * compiling the ANN
    * ANN function optimizers.
        Loss function: Binary Crossentropy
        Optimizer: Adam

     * Training the ANN on the Trainingset. (Using an batch_size and epoch)
     * Pridict the result set for single observation.
    

