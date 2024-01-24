# Working Principle
This section provides insights into the working principles of our algorithm developed in Python for calculating diffraction efficiency.

## Overview
The algorithm aims to determine diffraction efficiency through a series of computational steps implemented in Python. This section outlines the key concepts and methodologies behind our approach.

| ![Working Principle](https://github.com/weedu34/Diffraction_Effeciency/blob/main/Working_Principle.png)|
| :--: |
|**Figure 1: Working Principle**|

Figure 1 illustrates the foundational steps in our algorithm's working principle. Initially, our focus is on establishing the area of interest, a crucial step in determining diffraction efficiency. This involves the calculation of four boundary coordinates, facilitated by an intuitive Graphical User Interface (GUI). This process results in the computation of four boundary coordinates, providing a precise definition of the area under consideration. Within this defined area, we have strategically positioned one of our two photodiode power sensors. These sensors play a pivotal role in the efficiency calculation process. To comprehensively assess the diffraction efficiency across the specified area, the photodiode sensor undergoes controlled movements in both the x and y directions. This movement is facilitated by PI stages, allowing precise positioning within the defined region. As the sensor traverses the area of interest, data on diffraction efficiency is continuously collected. By systematically exploring the entire region, our algorithm derives a comprehensive understanding of efficiency variations across the specified area. There are some spots where our sensors cannot find the value due to movement. so there is some error is expected. 


## Working Steps
1. Users begin by providing the aperture size as a crucial parameter for the calculation.
2. Using the dedicated X-axis and Y-axis tabs within the [GUI](https://github.com/weedu34/Diffraction_Effeciency/wiki/Graphical-User-Interface), users manipulate the X and Y axes to reach the first designated coordinate, x1y1. Upon achieving the desired location (x1y1), users press the coordinate button within the [GUI](https://github.com/weedu34/Diffraction_Effeciency/wiki/Graphical-User-Interface#coordinate-button). This action effectively records both the x1y1 coordinate and the specified aperture size.
3. The next step involves the movement of only the X-axis to the subsequent position, x2y2 as shown in [Figure 1](https://github.com/weedu34/Diffraction_Effeciency/wiki/Working-Principle). Users employ the "Forward X-axis" button in the [GUI](https://github.com/weedu34/Diffraction_Effeciency/wiki/Graphical-User-Interface) using the designated step size to systematically advance the X-axis to the next position, x2y2. Once the desired location, x2y2, is achieved and reflected in the [GUI](https://github.com/weedu34/Diffraction_Effeciency/wiki/Graphical-User-Interface), users press the coordinate button. This action, executed within the [GUI](https://github.com/weedu34/Diffraction_Effeciency/wiki/Graphical-User-Interface), records both the x2y2 coordinate and the specified aperture size.
4. Proceeding with the efficiency calculation process, users input the desired step size and make use of the "Forward Y-axis" button in the [GUI](https://github.com/weedu34/Diffraction_Effeciency/wiki/Graphical-User-Interface). This combination facilitates a systematic advancement of the Y-axis to the targeted position, x3y3. Throughout the Y-axis movement, users monitor the [GUI](https://github.com/weedu34/Diffraction_Effeciency/wiki/Graphical-User-Interface) for real-time updates on the positions of the X and Y axes. Upon successfully reaching the desired location, x3y3, users press the coordinate button within the [GUI](https://github.com/weedu34/Diffraction_Effeciency/wiki/Graphical-User-Interface). This particular action records both the x3y3 coordinate and the specified aperture size.
5. Continuing with the efficiency calculation process, users utilize the "Backward X-axis" button in the [GUI](https://github.com/weedu34/Diffraction_Effeciency/wiki/Graphical-User-Interface) to initiate a controlled backward movement of the X-axis. This action moves the axes with the target position, x4y4. Once the desired location, x4y4, is achieved, users press the coordinate button within the [GUI](https://github.com/weedu34/Diffraction_Effeciency/wiki/Graphical-User-Interface). This specific action records both the x4y4 coordinate and the specified aperture size.
6. Advancing to the subsequent step in the efficiency calculation process, users perform a backward movement of the Y-axis to return the axes to the initial position, x1y1. Utilizing the "Backward Y-axis" button within the [GUI](https://github.com/weedu34/Diffraction_Effeciency/wiki/Graphical-User-Interface), users trigger a controlled backward movement of the Y-axis. This action efficiently aligns the axes with the initial position, x1y1. Given that the system has already stored the x1y1 coordinate from the initial setup, users opt not to press the coordinate button this time. The system retains the stored coordinate information.
7. With the coordinates and aperture size duly set, the next phase involves initiating the algorithm and getting the values of the sensor of the whole area set in the previous step but without inserting the DOE. This process is activated by pressing the Reference_Measurement button within the [GUI](https://github.com/weedu34/Diffraction_Effeciency/wiki/Graphical-User-Interface). The algorithm commences by moving the X-axis from the initial position (x1) to the next coordinate (x2). This movement occurs incrementally, with the step size equal to the aperture size specified in the initial steps. At each increment of the X-axis, the algorithm records the values of the sensors at that particular point. These values are then stored in the Python list named **Measurement_Reference.pkl**. This iterative process continues until the X-axis reaches the coordinate x2. Subsequently, the X-axis returns to the x1 position. Simultaneously, the Y-axis undergoes an incremental movement equivalent to the aperture size. This process ensures a comprehensive scan of the entire area of interest (AOI). The movement of axes is shown in the figure below.

| ![Axes Movement](https://github.com/weedu34/Diffraction_Effeciency/blob/main/Axes_Movement.png)|
| :--: |
|**Figure 2: Axes Movement**|

8. The subsequent step involves the calculation of sensor values in the presence of the Diffraction Optical Element (DOE) using the DOE Measurement button on the GUI. The algorithm initiates the computation in a manner akin to the previously described steps, systematically measuring and capturing sensor values within the defined area. The acquired sensor values are then stored in the Python list named Measurement_DOE.pkl. This step is crucial for assessing how the presence of the Diffraction Optical Element influences and alters sensor readings.

9. Once the calculations for sensor values in the reference (without DOE) and sensor values in the presence of DOE are completed and stored in their respective lists, the next crucial step is to calculate the efficiency. This calculation is performed using a straightforward formula [[3]](https://github.com/weedu34/Diffraction_Effeciency/wiki/Reference):


```math
\text{Efficiency} = \frac{\sum SensorValues^{Ref}}{\sum SensorValues^{DOE}}
```

## Notes
### Unit of Measurement:
All step sizes for the X and Y axes are in millimeters.
### Aperture Size:
The aperture size should be specified in millimeters. If the aperture size is initially given in micrometers, it must be converted to millimeters before entering it into the Aperture Size tab.