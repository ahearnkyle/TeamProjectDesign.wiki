IR Camera Setup
- The camera was calibrated by tracking a single beacon across the camera field of view
- The camera was oriented downwards and aimed at a white board
- The coordinates of each corner were recorded and marked the white board
- The camera height and dimensions of its field of view were measured
- From these, camera measurements can be correlated to real world distances

Results
- Camera is estimated to output 24 pixels per degree
- Horizontal frame is 1024 pixels and about 42.6 degrees
- Vertical frame is 768 pixels and about 31.5 degrees
- Note camera only detects beacons in a 33x23 degree window, but can track them to the edge

Configuring to Measure a Package
- To set up the camera, measure the real world distance (l) between beacons on the package
- Calculate fullFrameDistanceCm = l/(2*tan(17.75)). Note angles are in degrees
- This corresponds to the package distance from the camera which takes up the full vertical frame
- Hence, the corresponding frame size is set to 768 pixels in the code

ir_camera_setup.ino contains the code for the camera

TODO Add geometry explaining formulas and calculations