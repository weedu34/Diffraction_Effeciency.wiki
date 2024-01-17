# Working Principle
This section provides insights into the working principles of our algorithm developed in Python for calculating diffraction efficiency.

## Overview
The algorithm aims to determine diffraction efficiency through a series of computational steps implemented in Python. This section outlines the key concepts and methodologies behind our approach.

| ![Working Principle](https://github.com/weedu34/Diffraction_Effeciency/blob/main/Working_Principle.png)|
| :--: |
|**Figure 1: Working Principle**|

Figure 1 illustrates the foundational steps in our algorithm's working principle. Initially, our focus is on establishing the area of interest, a crucial step in determining diffraction efficiency. This involves the calculation of four boundary coordinates, facilitated by an intuitive Graphical User Interface (GUI). This process results in the computation of four boundary coordinates, providing a precise definition of the area under consideration. Within this defined area, we have strategically positioned one of our two photodiode power sensors. These sensors play a pivotal role in the efficiency calculation process. To comprehensively assess the diffraction efficiency across the specified area, the photodiode sensor undergoes controlled movements in both the x and y directions. This movement is facilitated by PI stages, allowing precise positioning within the defined region. As the sensor traverses the area of interest, data on diffraction efficiency is continuously collected. By systematically exploring the entire region, our algorithm derives a comprehensive understanding of efficiency variations across the specified area. There are some spots where our sensors cannot find the value due to movement. so there is some error is expected. 

## Graphical User Interface (GUI)
In this section, we will highlight the workings of our GUI.


| ![Graphical User Interface](https://github.com/weedu34/Diffraction_Effeciency/blob/main/GUI.png)|
| :--: |
|**Figure 2: Graphical User Interface**|


Figure 2 provides a visual representation of the Graphical User Interface (GUI) employed in our project. This interface plays a central role in facilitating key functionalities related to the definition of the area of interest for diffraction efficiency assessment.

### X-axis Tab Interface
Within the X-Axis tab, you'll find two buttons: Forward X-axis and Backward X-axis, accompanied by a text input for specifying the step size (in millimeters) for X-axis movement.
#### Forward X-axis Button
The Forward X-axis button is designed to shift the X-axis from its current position by the entered step size in the forward direction.

#### Backward X-axis Button
Similarly, the Backward X-axis button functions identically to the Forward X-axis button but operates in the backward direction.
#### Step Size Input
Adjacent to the buttons, a text input field allows users to enter the desired step size for X-axis movement.

#### Special Functionality
Notably, if the Forward X-axis button is pressed without entering a step size, the system retrieves and displays the current position of the X-axis. Also, You can see the current value of the X-axis in the X-Axis Tab.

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


### Z-axis Tab Interface
Within the Z-axis tab, you'll find two buttons: Forward Z-axis and Backward Z-axis, accompanied by a text input for specifying the step size (in millimeters) for Z-axis movement.
#### Forward Z-axis Button
The Forward Z-axis button is designed to shift the Z-axis from its current position by the entered step size in the forward direction.

#### Backward Z-axis Button
Similarly, the Backward Z-axis button functions identically to the Forward Z-axis button but operates in the backward direction.
#### Step Size Input
Adjacent to the buttons, a text input field allows users to enter the desired step size for Z-axis movement.

#### Special Functionality
Notably, if the Forward Z-axis button is pressed without entering a step size, the system retrieves and displays the current position of the Z-axis.

