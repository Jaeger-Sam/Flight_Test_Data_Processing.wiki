System identification workflow:

<img width="1486" height="402" alt="image" src="https://github.com/user-attachments/assets/0a49630e-1c67-4c41-9469-c5d24daef9eb" />

The system identification workflow uses the data structures generated from the `read_flight_test_data.fcn`, `process_FMUR_data.fcn`, and `process_n580_data.fcn`. From these data structures, multiple maneuvers can be cropped and used for system identification. 

The crop_flight_test_data.fcn will prompt the user to plot time histories of a predefined set of variables and then the user will select the portions of data to use. The `crop_flight_test_data.fcn` will return indices of each of the cropped maneuvers from the FMU-R and n580, GPS timestamps, and maneuver labels. The GPS timestamps are used to sync the FMU-R and n580 datasets. If GPS is not available, the `align_gyro_thist.fcn` will attempt to sync the two systems based on the gyro sensors (this only works if the cropped maneuver is long enough to align). If the maneuver cannot be aligned then there is an option to use the IMU data from the FMU-R. Accelerometer and gyroscope biases can be estimated using the `crop_IMU_bias.fcn` which prompts the user to crop IMU time history data while the aircraft is stationary on the ground (prior or after the flight).

After a predefined set of maneuvers are cropped and aligned, the format_process_maneuvers.m script can be called to format, filter, and configure the data for system identification. This script calls a number of functions and allows the user to plot and inspect the cropped maneuvers further. Calibration data is needed to generate angles for the angle of attack and sideslip probe, control surfaces, and pitot-static system. There is functionality to calibrate the pitot-static system (estimate the bias and scale factor errors) via GPS if there was no wind while the data is being collected.

The `regress_aero_coef.fcn`