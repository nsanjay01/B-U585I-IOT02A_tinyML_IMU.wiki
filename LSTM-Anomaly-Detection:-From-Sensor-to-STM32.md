# LSTM Anomaly Detection: From Sensor to STM32

This project implements an Intelligent Anomaly Detection system using an LSTM Autoencoder. It leverages the UCI HAR Dataset for base motion knowledge and performs Transfer Learning to adapt to specific hardware mounting and sensor noise.

## System Architecture
   
1. **Sensor**: ISM330DHCX (6-Axis: Accel + Gyro)

2. **Sampling**: 52Hz (to match UCI dataset's 50Hz context)

3. **Model**: LSTM Autoencoder (Temporal Pattern Recognition)

4. **Target**: STM32U585 (ARM Cortex-M33)

## Phase 1: Data Collection (Firmware)
To train the model, we stream raw 6-axis data via UART. The STM32 must be configured to 52Hz.
### 1. Linker Configuration
Since we are using printf with floats in VS Code/CMake, ensure your CMakeLists.txt includes the float support flag:
```
target_link_options(${CMAKE_PROJECT_NAME} PRIVATE
    -u _printf_float
    --specs=nano.specs
)
```
### 2. Logging Code
```
// Inside while(1) loop
if (dataRdyIntReceived > 0) {
    dataRdyIntReceived = 0;
    ISM330DHCX_Axes_t acc, gyro;
    ISM330DHCX_ACC_GetAxes(&MotionSensor, &acc);
    ISM330DHCX_GYRO_GetAxes(&MotionSensor, &gyro);

    // Format: AccX,AccY,AccZ,GyroX,GyroY,GyroZ (scaled to G's and dps)
    UART_Printf_DMA("%.3f,%.3f,%.3f,%.3f,%.3f,%.3f\r\n", 
                   (float)acc.x/1000.0f, (float)acc.y/1000.0f, (float)acc.z/1000.0f,
                   (float)gyro.x/1000.0f, (float)gyro.y/1000.0f, (float)gyro.z/1000.0f);
}
```
## Phase 2: AI Pipeline (Google Colab)
### 1. Data Preparation
We use the UCI HAR Dataset and resample it to a 50-sample window (1 second of motion).
```
import tensorflow as tf
from scipy import signal

# Resample UCI 128-sample windows to 50-sample windows
x_train_uci = signal.resample(uci_raw_data, 50, axis=1)
```
### 2. The LSTM Autoencoder Model
The model "compresses" 6-axis movement into a bottleneck and reconstructs it.
```
def build_lstm_ae(input_shape=(50, 6)):
    model = tf.keras.models.Sequential([
        tf.keras.layers.Input(shape=input_shape),
        tf.keras.layers.LSTM(32, return_sequences=False),
        tf.keras.layers.RepeatVector(input_shape[0]),
        tf.keras.layers.LSTM(32, return_sequences=True),
        tf.keras.layers.TimeDistributed(tf.keras.layers.Dense(input_shape[1]))
    ])
    return model
```

### 3. Transfer Learning
We freeze the encoder to keep the universal motion knowledge and fine-tune the decoder with custom hardware data.
```
model.layers[0].trainable = False  # Freeze LSTM Encoder
model.compile(optimizer='adam', loss='mse')
model.fit(x_custom, x_custom, epochs=15)
```
### Phase 3: Threshold Calculation
Anomaly detection is based on Reconstruction Error (MSE).
* **Mean MSE**: 0.318
* **Standard Deviation**: 4.843
* **Recommended Threshold**: 14.849
If `Live_MSE > Threshold` , an anomaly is triggered.

## Phase 4: Deployment (TFLite Micro)
To convert the model for the STM32U5, we use a static batch size to avoid `TensorList` errors.
### Conversion Script
```
run_model = tf.function(lambda x: model(x))
concrete_func = run_model.get_concrete_function(tf.TensorSpec([1, 50, 6], tf.float32))
converter = tf.lite.TFLiteConverter.from_concrete_functions([concrete_func])
converter.optimizations = [tf.lite.Optimize.DEFAULT]
converter._experimental_lower_tensor_list_ops = True 
tflite_model = converter.convert()
```
## Inference Logic (C code)
1. Fill a `float buffer[50][6]`.
2. Run `interpreter->Invoke()`.
3. Calculate Euclidean distance between `input` and `output`.
4. If `distance > 14.849` , light up the Red LED.


## References
* [UCI Machine Learning Repository: HAR Dataset ](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones)
* [TensorFlow Lite Micro Documentation](https://www.tensorflow.org/lite/microcontrollers)
* [ISM330DHCX Datasheet (STMicroelectronics)](https://www.st.com/resource/en/datasheet/ism330dhcx.pdf)