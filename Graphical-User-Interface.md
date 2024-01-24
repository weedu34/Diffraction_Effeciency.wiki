## Graphical User Interface (GUI)
In this section, we will highlight the workings of our GUI.


| ![Graphical User Interface](https://github.com/weedu34/Diffraction_Effeciency/blob/main/GUI.png)|
| :--: |
|**Figure 2: Graphical User Interface**|


Figure 2 provides a visual representation of the Graphical User Interface (GUI) employed in our project. This interface plays a central role in facilitating key functionalities related to the definition of the area of interest for diffraction efficiency assessment.

### Input parameters
#### Wavelength
The wavelength serves as the initial input parameter for the efficiency calculation process. This parameter is a fundamental aspect of optical measurements and is specifically expressed in nanometers (nm).

#### Aperture
The aperture size represents the second critical input parameter in our algorithm, and it is denoted in millimeters. The aperture size directly determines the step sizes along the X and Y axes when the algorithm commences the process of capturing sensor values in both reference measurement and DOE measurement.

### X-axis Tab Interface
Within the X-Axis tab, you'll find two buttons: Forward X-axis and Backward X-axis, accompanied by a text input for specifying the step size (in millimeters) for X-axis movement.
#### Forward X-axis Button
The Forward X-axis button is designed to shift the X-axis from its current position by the entered step size in the forward direction.

#### Backward X-axis Button
Similarly, the Backward X-axis button functions identically to the Forward X-axis button but operates in the backward direction.
#### Step Size Input
Adjacent to the buttons, a text input field allows users to enter the desired step size for X-axis movement.

#### Special Functionality
Notably, if the Forward X-axis button is pressed without entering a step size, the system retrieves and displays the current position of the X-axis. Also, You can see the current value of the X-axis in the X-Axis Tab. You must press the enter button after entering the step size value.

### Y-axis Tab Interface
Within the Y-axis tab, you'll find two buttons: Forward Y-axis and Backward Y-axis, accompanied by a text input for specifying the step size (in millimeters) for Y-axis movement.
#### Forward Y-axis Button
The Forward Y-axis button is designed to shift the Y-axis from its current position by the entered step size in the forward direction.

#### Backward Y-axis Button
Similarly, the Backward Y-axis button functions identically to the Forward Y-axis button but operates in the backward direction.
#### Step Size Input
Adjacent to the buttons, a text input field allows users to enter the desired step size for Y-axis movement.

#### Special Functionality
Notably, if the Forward Y-axis button is pressed without entering a step size, the system retrieves and displays the current position of the Y-axis.
Also, You can see the current value of the Y-axis in the Y-Axis Tab. You must press the enter button after entering the step size value.

### Z-axis Tab Interface
Within the Z-axis tab, you'll find two buttons: Forward Z-axis and Backward Z-axis, accompanied by a text input for specifying the step size (in millimeters) for Z-axis movement.
#### Forward Z-axis Button
The Forward Z-axis button is designed to shift the Z-axis from its current position by the entered step size in the forward direction.

#### Backward Z-axis Button
Similarly, the Backward Z-axis button functions identically to the Forward Z-axis button but operates in the backward direction.
#### Step Size Input
Adjacent to the buttons, a text input field allows users to enter the desired step size for Z-axis movement.

#### Special Functionality
Notably, if the Forward Z-axis button is pressed without entering a step size, the system retrieves and displays the current position of the Z-axis. Also, You can see the current value of the Z-axis in the Z-Axis Tab. You must press the enter button after entering the step size value.

### Sensor Measurement Button
The sensor measurement button is used to measure the values of two photodiode power sensors which are connected to the Thorlabs PM320E - Dual-Channel Benchtop Power and Energy Meter Console. Upon pressing the Sensor Measurement button, the system triggers the Thorlabs PM320E console to measure and retrieve the values from the connected photodiode power sensors. The console, designed for dual-channel measurements, ensures accurate and concurrent data acquisition from both sensors. You can see the values of both sensors at the end **Sensor 1 Value** and **Sensor 2 Value** respectively.

### Coordinate button
The Coordinate button plays a crucial role in storing the current positions of the x and y-axes, as well as the aperture size. These coordinates are then saved within a Python list named **Coordinates.pkl** for subsequent processing. When the user moves the x and y-axes to desired positions (e.g., x1y1, x2y2, x3y3, x4y4), pressing the Coordinate button triggers the storage of separate values for each coordinate. Each press of the button updates the Coordinates.pkl list with the latest set of coordinates, facilitating organized data management. The Coordinates.pkl list serves as a repository for the stored coordinates. It is regularly updated each time the Coordinate button is pressed, ensuring that the most recent data is available for further analysis and processing.

### Reference Measurement:
The Reference Measurement button serves a specific purpose in the efficiency calculation process. This functionality is executed without the presence of the Diffraction Optical Element (DOE). The algorithm measures the sensor values within the selected area without the involvement of the Diffraction Optical Element.
#### Notes 
- The DOE is not inserted in this step.
- Sensor must be at x1y1 point.

### DOE Measurement
The DOE Measurement button is employed to measure sensor values within a designated area, and the acquired data is stored in the Python list named **Measurement_DOE.pkl**. The algorithm measures sensor values within the selected area, considering the presence and influence of the DOE.
#### Notes 
- The Diffraction Optical Element (DOE) is installed for this particular measurement step.
- Sensor must be at x1y1 point.

### Scan AOI button
Users select and store specific coordinates (x1y1, x2y2, x3y3, x4y4) using the Coordinate button. Upon pressing the SCAN AOI button, the system retrieves the stored coordinates from the Coordinates.pkl list. It then systematically scans the entire area within the specified coordinates. At each step of the scan, the system collects and records the values of the sensors. These values provide insights into the variations in sensor readings across the defined area. The acquired sensor values during the scan are logged or recorded in the Python list for further analysis, visualization, or any subsequent processing steps.
