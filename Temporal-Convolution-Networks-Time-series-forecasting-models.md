## Introduction 

- TCNs exhibit longer memory than recurrent architectures with the same capacity.

- Performs better than LSTM/GRU on long time series (Seq. MNIST, Adding Problem, Copy Memory, Word-level PTB...).

- Parallelism (convolutional layers), flexible receptive field size (how far the model can see), stable gradients (compared to backpropagation 
  through time, vanishing gradients)...

![TCN](https://github.com/philipperemy/keras-tcn/blob/master/misc/Dilated_Conv.png)

## TCN Layers

```python
TCN(
    nb_filters=64,
    kernel_size=3,
    nb_stacks=1,
    dilations=(1, 2, 4, 8, 16, 32),
    padding='causal',
    use_skip_connections=True,
    dropout_rate=0.0,
    return_sequences=False,
    activation='relu',
    kernel_initializer='he_normal',
    use_batch_norm=False,
    use_layer_norm=False,
    use_weight_norm=False,
    go_backwards=False,
    return_state=False,
    **kwargs
)
```
For more detail about argument check [this](https://github.com/philipperemy/keras-tcn#arguments)


## Input shape
3D tensor with shape (batch_size, timesteps, input_dim).


## Hyper-parameters
```python
class TCNModel:
        ...
        self.MODEL_HYPERPARAMS: dict = {
            'learning_rate': 0.01,
            'unit1': 32,
            'dropout1': 0.3,
            'unit2': 32,
            'dropout2': 0.1,
            'batch_size': 64,
        }
```

Above are the values of several hyper-parameters

## Train Model


```python

    def train_model(self, training_input: np.ndarray, training_output: np.ndarray, learning_rate: float, 
                    batch_size: int):
        model: Sequential = Sequential([
                    TCN(input_shape = (training_input.shape[1], training_input.shape[2])),
                    Dense(self.OUTPUT_SIZE)
        ])
        def scheduler(epoch, lr):
            if epoch < 10:
                return lr
            else:
                return lr * tf.math.exp(-0.1)
        optimizer = tf.keras.optimizers.Adam(learning_rate=learning_rate)
        model.compile(loss = 'mse', optimizer = optimizer)
        early_stopping = callbacks.EarlyStopping(monitor = 'val_loss', patience = 5, 
                                                mode = 'min', min_delta = 0.0001, 
                                                restore_best_weights = True)
        lr_scheduler = callbacks.LearningRateScheduler(scheduler)
        model.fit(training_input, training_output, epochs = 100, shuffle = False, 
                    validation_split = 0.2, callbacks = [early_stopping, lr_scheduler], 
                    verbose = 0, batch_size = batch_size)
        return model

```


The `train_model` function trains a sequential model using the provided input and output data.

### Parameters

- `training_input`: NumPy array representing the input data for training.
- `training_output`: NumPy array representing the output data for training.
- `learning_rate`: Float value indicating the learning rate for optimization.
- `batch_size`: Integer value specifying the batch size for training.

### Model Architecture

The function creates a sequential model with the following layers:

1. **TCN Layer**: A TCN layer is added to the model. It takes the `input_shape` parameter, which is a tuple representing the shape of the input data. The `input_shape` is determined based on the dimensions of the `training_input` array.

2. **Dense Layer**: A Dense layer is added to the model. The number of units in this layer is specified by `self.OUTPUT_SIZE`, which should be defined elsewhere in the code.

### Optimization and Training

- The model is compiled using the Adam optimizer with the specified learning rate.
- The mean squared error (`mse`) is used as the loss function.
- Early stopping is implemented with the `EarlyStopping` callback, monitoring the validation loss (`val_loss`). Training will stop if no improvement is observed for `patience` number of epochs. The best weights are restored when training stops.
- A learning rate scheduler is implemented using the `LearningRateScheduler` callback. It adjusts the learning rate based on the scheduler function.
- The model is trained for a maximum of 100 epochs, with a validation split of 0.2 (20% of the data used for validation).
- The training process includes the early stopping and learning rate scheduler callbacks.
- The trained model is returned by the function.



## Prepare Training Data

```python
    def prepare_training_data(self, training_data):
        total: int = self.INPUT_SIZE + self.OUTPUT_SIZE
        training_input: list = list()
        training_output: list = list()
        for i in range(0, len(training_data) - total, 1):
            train_input_i = training_data[i: i + self.INPUT_SIZE]
            train_output_i = training_data[i + self.INPUT_SIZE: i + total, 0]
            training_input.append(train_input_i)
            training_output.append(train_output_i)
        training_input = np.array(training_input)
        training_output = np.array(training_output)
        return training_input, training_output
```


The `prepare_training_data` function prepares the training dataset for the model.

### Parameters

- `training_data`: The input training data.

### Steps

1. The total size of each training sample is calculated by adding the input size (`self.INPUT_SIZE`) and output size (`self.OUTPUT_SIZE`).
2. Empty lists, `training_input` and `training_output`, are initialized to store the input and output data for training.
3. A loop iterates over the training data to create training samples.
   - Starting from index `i=0` and moving in steps of 1, each training sample is formed.
   - `train_input_i` represents the input sequence from index `i` to `i + self.INPUT_SIZE`.
   - `train_output_i` represents the corresponding output value at index `i + self.INPUT_SIZE`.
   - The input and output data for each training sample are appended to `training_input` and `training_output` lists, respectively.
4. The `training_input` and `training_output` lists are converted to NumPy arrays.
5. The prepared training input and output arrays are returned from the function.



## Scale and Transform Data

```python
    def scale_and_transform_data(self, training_input, training_output):
        input1_scaler: MaxAbsScaler = MaxAbsScaler()
        input2_scaler: MaxAbsScaler = MaxAbsScaler()
        output_scaler: MaxAbsScaler = MaxAbsScaler()
        training_input[:, :, 0] = input1_scaler.fit_transform(training_input[:, :, 0].reshape(-1, 1)).reshape(training_input.shape[0], -1)
        training_input[:, :, 1] = input2_scaler.fit_transform(training_input[:, :, 1].reshape(-1, 1)).reshape(training_input.shape[0], -1)
        training_output = output_scaler.fit_transform(training_output)
        return training_input, training_output, input1_scaler, input2_scaler, output_scaler

```

The `scale_and_transform_data` function scales and transforms the training input and output data.

### Parameters

- `training_input`: The input data for training.
- `training_output`: The output data for training.

### Steps

1. Three `MaxAbsScaler` objects are initialized: `input1_scaler` for the first input dimension, `input2_scaler` for the second input dimension, and `output_scaler` for the output data.
2. The first input dimension of `training_input` is reshaped as a column vector using `reshape(-1, 1)`.
3. The reshaped first input dimension is then scaled using `input1_scaler.fit_transform`, which scales the data to the range [-1, 1].
4. The scaled first input dimension is reshaped back to the original shape using `reshape(training_input.shape[0], -1)`.
5. Steps 2-4 are repeated for the second input dimension using `input2_scaler`.
6. The `training_output` is scaled using `output_scaler.fit_transform`, which also scales the data to the range [-1, 1].
7. The scaled `training_input`, `training_output`, and the three scaler objects are returned from the function.


## Prepare Forecast Input

```python
    def prepare_forecast_input(self, merged_prices_df: pd.DataFrame, model_id: int):
        forecast_input = merged_prices_df[[self.target_mandi, self.surrogate_mandi]].values
        forecast_input = forecast_input[-(self.INPUT_SIZE):, :]
        forecast_input = np.array([np.array(forecast_input)])
        ''' Use scalers to scale the input '''
        input_scaler_target = joblib.load(os.path.join(self.saved_scaler_dir, f'model_{model_id}', f'input_scaler_{self.target_mandi}.save'))
        input_scaler_surrogate = joblib.load(os.path.join(self.saved_scaler_dir, f'model_{model_id}', f'input_scaler_{self.surrogate_mandi}.save'))
        ''' Reshape the input to the desire input required by tcn model '''
        transformed_target = input_scaler_target.transform(forecast_input[:, :, 0].reshape(-1, 1)) 
        transformed_surrogate = input_scaler_surrogate.transform(forecast_input[:, :, 1].reshape(-1, 1)) 
        forecast_input[:, :, 0] = transformed_target.reshape(forecast_input.shape[0], -1)
        forecast_input[:, :, 1] = transformed_surrogate.reshape(forecast_input.shape[0], -1)
        return forecast_input
```


The `prepare_forecast_input` function prepares the forecast input data for making predictions.

### Parameters

- `merged_prices_df`: A Pandas DataFrame containing merged prices data.
- `model_id`: An integer representing the model identifier.

### Steps

1. The function retrieves the target and surrogate mandi columns from `merged_prices_df` and assigns them to the `forecast_input` variable.
2. The `forecast_input` is truncated to the last `self.INPUT_SIZE` rows.
3. The `forecast_input` is reshaped as a 3D NumPy array with a single element array containing the `forecast_input` array.
4. Two `input_scaler` objects, `input_scaler_target` and `input_scaler_surrogate`, are loaded from the saved scaler files using `joblib.load`.
5. The first dimension of the target input is transformed using `input_scaler_target.transform` and reshaped to the original shape.
6. The first dimension of the surrogate input is transformed using `input_scaler_surrogate.transform` and reshaped to the original shape.
7. The transformed target and surrogate inputs are assigned back to the `forecast_input`.
8. The `forecast_input` is returned from the function.


