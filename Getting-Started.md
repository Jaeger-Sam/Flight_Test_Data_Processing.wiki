To get started, download this toolbox and add the folder of functions to your MATLAB [path](https://www.mathworks.com/help/matlab/ref/pathtool.html).

To read in data, call the `read_flight_test_data.fcn`. This function will ask for the `.mat` file from the FMU-R as well as the attitude, nav, position, and velocity `.csv` files from the n580. Finally this function will ask the user to to crop / align the FMUR/n580, plot, and save the data.

`>> test_data = read_flight_test data;`

The command line will look like this:

<img width="460" height="241" alt="image" src="https://github.com/user-attachments/assets/42c21108-5ff1-4cc6-983e-77fcd24b797f" />


The FMUR and n580 data can be plotted with the `flight_test_plots_FMUR.fcn` and `flight_test_plots_n580.fcn` respectively. The FMUR plotting function requires a calibration data structure (`cal`) to map voltages from the potentiometer to angles of the control surfaces and AoA/AoS probes as well as removing bias/scale factor errors that the air data pressure sensors have.

`>>flight_test_plots_FMUR(test_data.FMUR,cal,tf_save_fig,i_FMUR_s,i_FMUR_e);`

`>>flight_test_plots_n580(n580,tf_save_fig,i_n580_raw_se,i_n580_filt_se)`


To crop and process the `test_data` data structure, call the `crop_flight_test_data(test_data).fcn`. This function will return the cropping start/end GNSS timestamps, FMU-R indices, n580 indices, and maneuver_labels. This function can automatically crop the data based on when a GNSS signal is obtained or a plot will pop up and the user can manually crop the data. The command line cropping routine will look like the following:

<img width="445" height="580" alt="image" src="https://github.com/user-attachments/assets/78e4a3ce-f2b6-4452-ac97-94d9258d81c3" />

A warning will be displayed if the number of measurements are not the same between the different data structures. The data can be further aligned using the `algin_gyro_thist.fcn`.


Using the `i_FMUR_se` indices outputted from the `crop_flight_test_data.fcn`, the FMUR data can be processed using the `process_FMUR_data.fcn`. The processed data structure will convert the cropped FMUR data into US units, the aircraft body frame, airspeeds, altitues, and angles (using the same `cal` data structure file input). Finally altimeter and temperature information are needed for density/altitude/airspeed calculations.

`>>data_FMUR = process_FMUR_data(test_data, i_FMUR_se, cal, altimeter, temperature);`

Likewise, the cropped n580 data can be processed using the `process_n580_data.fcn`. Like the `process_FMUR_data.fcn`, the n580 processing function converts the n580 data into US units, the aircraft body frame. Either GNSS timestamps or n580 indices can be inputted.

`>> data_n580 = process_n580_data(test_data, t_GNSS_start,t_GNSS_end,i_n580_raw_se,i_n580_filt_se);`

Finally, the FMUR and n580 data processed structures can be combined if their cropped lengths are the same (the number of data points are the same). This new data structure is the same as the `data_FMUR` data structure but replaces all of the variables that the n580 senses/estimates with the n580 values.

`>>data_int = combine_n580_FMUR_data(data_FMUR,data_n580);` 



