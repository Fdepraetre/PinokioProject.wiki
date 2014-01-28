To detect face, the python interface of the library [opencv](http://opencv.org/) has been used. Opencv is a free and open source computer vision library. It's release under a BSD license. It includes hundreds of computer vision algorithm.

OpenCV includes face detection funcions. We used the [cv2.CascadeClassifier](http://docs.opencv.org/modules/objdetect/doc/cascade_classification.html?highlight=cascadeclassifier#cv2.CascadeClassifier) function. This function take a path to a .xml which describe the classifier. We used the "haarcascade_frontalface_default.xml" distributed with opencv.

The output is a list of 4-tuple. Those tuple represent a rectangle center around the face. From this rectangle, a circle is calculated.


[back to implementation](Implementation)