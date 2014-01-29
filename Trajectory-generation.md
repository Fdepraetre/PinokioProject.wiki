For the trajectory generation we have implemented a bang-bang law on acceleration.

To use the trajectory controller , you need to create the controller.

And after you need to set your aim with the method **set**

When you have set the end point, you just need to call the *update** method

* __init__
  * Parameters : 
    * Speed max
    * Acceleration max
    * Dimension of elements


* __set__
  * Compute the different parameters for the trajectory
  * Parameters : 
    * Init point ( with dimension signified in initialisation)
    * End point ( with dimension signified in initialisation)
  * Return : no return

* __update__
  * Parameters : No parameters
  * Return     : Boolean ( True if movement is ended)



[back to implementation](Implementation)