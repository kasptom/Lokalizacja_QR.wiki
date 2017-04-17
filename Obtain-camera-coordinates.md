Given rotation vector and coordinates of one of the corners in qr code coordinates system (e.g. the top-left corner - (0,0,0)) it is possible to get coordinates of the camera.
Using [cv2.solvePnP()](http://docs.opencv.org/3.0-beta/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html#solvepnp) function we can obtain rotation vector: r_vec
Then for later calculations we need to obtain rotation matrix from r_vec. To do it we use [cv2.Rodrigues()](http://docs.opencv.org/3.0-beta/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html#rodrigues) function.
Then we calculate: 

![](http://quicklatex.com/cache3/0e/ql_04f5128cf617f1c15d1a0b74fdbf440e_l3.png)

to obtain coordinates of the camera

https://math.stackexchange.com/questions/82602/how-to-find-camera-position-and-rotation-from-a-4x4-matrix