### Aperture of the camera
First the camera aperture have to be compute. To do so, the top actuator, head actuator and the camera have to be mount. Then choose a point in the camera field of view. Display the camera image on your computer screen and then using the command line interface or the graphical interface provided in this project do the following step.

* Move the head motor to put the chosen point at the right of the camera field of view.
* Save the current value of the head motor
* Move the head motor to put the chosen point at the left of the camera field of view.
* Save the current value of the head motor
* Compute the horizontal aperture of the camera by substracting the two value.
* Repeat previous operation for vertical aperture

With this method for the logitech C525, about 50 degree have been obtain for the horizontal aperture and 30 degree for the vertical aperture. 

### Centering the head
To put the head in the center of the camera field of view, the method is basic. The face detection return a circle. From the circle center the horizontal and vertical distances to the center of the image can be compute. Then the angle between the center of the face and the center of the field of wiew have to be compute. To do so, a simple cross-multiplication is used. For instance to compute the horizontal angle knowing the distance between the face and the image center, we know that the width of the image correspond to the horizontal aperture.

Horizontal Angle =  Horizontal Aperture * Distance / Width

The same method can be used for the vertical Angle. Then to center the face, the top and head actuator have to been moved from the two previous computed angle.



[back to implementation](Implementation)