# ism330dhcx datasheet
Here is the link - https://www.st.com/resource/en/datasheet/ism330dhcx.pdf

Board Support Package (BSP) driver for the B-U585I-IOT02A Discovery kit. It acts as an abstraction layer between your high-level application and the low-level hardware registers of the sensors.

The board features two physical chips:

1. **ISM330DHCX (Instance 0)**: A 3D Accelerometer and 3D Gyroscope.
2. **IIS2MDC (Instance 1)**: A 3D Magnetometer.

## Understanding the Structure
The driver uses an **Object-Oriented** approach in **C**:

* **Instances**: 0 for Accel/Gyro, 1 for Magnetometer.
* **Functions**: MOTION_ACCELERO, MOTION_GYRO, or MOTION_MAGNETO.
* **Axes Structure**: Data is returned in a struct containing x, y, and z values (usually in mg for acceleration and mdps for gyroscope).

## How to Initialize and Read (Step-by-Step)
To use the Accelerometer and Gyroscope, you only need to interact with Instance 0
**1. Initialization**
You must initialize the instance and specify which functions you want to use.
    #include "b_u585i_iot02a_motion_sensors.h"

void Sensor_Setup(void) {
    // Initialize Instance 0 for both Accelerometer and Gyroscope
    if (BSP_MOTION_SENSOR_Init(0, MOTION_ACCELERO | MOTION_GYRO) != BSP_ERROR_NONE) {
        // Error handling
    }

    // Enable the functions (they are initialized but off by default)
    BSP_MOTION_SENSOR_Enable(0, MOTION_ACCELERO);
    BSP_MOTION_SENSOR_Enable(0, MOTION_GYRO);
    }

**2. Reading Data**
    void Read_Data(void) {
    BSP_MOTION_SENSOR_Axes_t accel_axes;
    BSP_MOTION_SENSOR_Axes_t gyro_axes;

    // Read Accelerometer (Instance 0, Function ACCELERO)
    if (BSP_MOTION_SENSOR_GetAxes(0, MOTION_ACCELERO, &accel_axes) == BSP_ERROR_NONE) {
        // Data is in accel_axes.xval, .yval, .zval
        // Values are typically in mg (milli-gravity)
    }

    // Read Gyroscope (Instance 0, Function GYRO)
    if (BSP_MOTION_SENSOR_GetAxes(0, MOTION_GYRO, &gyro_axes) == BSP_ERROR_NONE) {
        // Data is in gyro_axes.xval, .yval, .zval
        // Values are typically in mdps (milli-degrees per second)
    }
    }

**Summary Table of Functions**


    Task	           Function to Call	                   Parameters
    Start Sensor	BSP_MOTION_SENSOR_Init	                 Instance (0), Functions (ORed)
    Power On	        BSP_MOTION_SENSOR_Enable	         Instance (0), Function
    Get Data	        BSP_MOTION_SENSOR_GetAxes	         Instance (0), Function, &AxesStruct
    Change ODR	        BSP_MOTION_SENSOR_SetOutputDataRate	 Instance (0), Function, float Odr