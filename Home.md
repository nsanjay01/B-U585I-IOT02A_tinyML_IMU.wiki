# Welcome to the B-U585I-IOT02A_tinyML_IMU wiki!

## Wiki: Integrating LiteRT and BSP Drivers
### 1. Project Architecture

The project now combines three major software layers:

1. **Application Layer**: app_main.cpp (The AI logic).

2. **Middleware Layer**: LiteRT (TensorFlow Lite Micro) and its third-party dependencies (Flatbuffers, KissFFT).

3. **Hardware Layer (BSP)**: Board Support Package for the B-U585I-IOT02A, enabling high-level access to the onboard IMU (ISM330DHCX).


### 2. CMake Configuration Logic

The CMakeLists.txt has been updated to handle the complexity of C++ library integration and recursive file discovery.
Key Definitions

   * **TF_LITE_STATIC_MEMORY**: Essential for Microcontrollers. It tells the library not to use dynamic memory allocation (malloc), ensuring the AI runs entirely within the predefined tensor_arena.

   * **CMSIS_NN**: Enables optimized kernels for ARM Cortex-M processors, significantly speeding up operations like FULLY_CONNECTED.

### Handling Source Conflicts

We use file(GLOB_RECURSE) to find all LiteRT sources, but we manually exclude the default "generic" files to favor our STM32-optimized implementations:
CMake

    list(REMOVE_ITEM TFLM_SOURCES
    ".../debug_log.cc"  # We use our UART implementation
    ".../micro_time.cc" # We use HAL_GetTick()
    ".../system_setup.cc"
    )

### 3. Directory Structure

To maintain a clean build, the project follows this organization:

    Folder	                           Description
    Core/Src	                   Contains the "Hardware Bridge" files (debug_log, micro_time) and the AI entry point.
    Middlewares/LiteRT	           The core AI engine, including tensorflow, third_party, and signal processing folders.
    Drivers/b-u585i-iot02a-bsp	   ST's drivers for board sensors (Accelerometer, Gyroscope

### 4. Hardware Integration: The IMU

By adding the BSP files, we can now feed real-time physics data into the AI model.
Data Flow Pipeline:

   1. **Sensor Acquisition**: BSP reads raw X,Y,Z data from the ISM330DHCX sensor via I2C.

   2. **Normalization**: Raw int16 values are converted to float to match the model's input requirements.

   3. **Inference**: The LiteRT interpreter processes the data through the neural network.

   4. **Action**: Results are logged via MicroPrintf or used to trigger onboard LEDs.

 Here is the link for stm32 BSP - https://www.st.com/resource/en/user_manual/um2298-stm32cube-bsp-drivers-development-guidelines-stmicroelectronics.pdf

### 5. Build Instructions

   1. Ensure the Middlewares/LiteRT folder contains the required third-party headers (Flatbuffers, Ruy, etc.).

   2. Select the B-U585I-IOT02A_tinyML_IMU project in your IDE.

   3. Clean the build folder if you have added new BSP files to ensure they are indexed.

   4. Flash and monitor the Serial Terminal (115200 Baud).

