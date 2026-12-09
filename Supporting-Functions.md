The following functions are included in the toolbox...

* `Air_Data_KF.fcn`
> Runs a model free Kalman filter on air data, IMU, and attitude measurements.

* `air_data_tip_to_CG.fcn`
> Translates the air data velocities measured by the probe to the center of gravity of the aircraft.

* `align_gyro_thist.fcn`
> attempts to time sync the n580 to the FMU-R data based on gyro responses. This is done to avoid using GPS time tagging. This function relies on the built in "alignsignals.fcn" in MATLAB. This function will attempt to align "filtered" and "raw" n580 data by syncing to the ending timestep of the raw GPS time tag from the n580.


* `animate_flight_test.m`
> This script formats the FMUR and n580 data into the appropriate form for the `aircraft_3d_animation.fcn`. This will uses the IBIS 3d model for the
animation. For more information on the animation code refer to: https://github.com/Ro3code/aircraft_3d_animation

* `calc_thrust.fcn`
> Calculates thrust of a fixed-pitch propeller driven aircraft given rpm, air data, and propeller information.

* `calc_prop_torque.fcn`
> Calculates torque of a fixed-pitch propeller driven aircraft given rpm, air data, and propeller information.

* calibrate_diff_press.fcn
> Finds the differential pressure scale factor and bias errors via ordinary least squares using GPS velocity and pitch/yaw attitude measurements. Additionally a constant wind vector in the NED frame is needed. The measurement model assumes that:
       Dp_meas = (1 + lam_Dp) * Dp_true + b_Dp.
Freestream pressure and temperature measurements are optional inputs and by default they are set to sea level conditions.

* `calibrate_static_press.fcn`
> Computes the static pressure sensor bias and scale factor error given an INS altitude time history, and current altimeter setting. Default will be set the scale factor error to zero. The measurement model assumes: p_static_meas = (1 + lam_p_static)*p_inf_true + b_p_static
This function estimates the true freestream pressure (p_inf) based on the INS altitude, current altimeter setting, and a model of the standard atmosphere via least squares. The model for pressure altitude (corrected for nonstandard pressure) can be found in "Pitot-Statics and the Standard Atmosphere" by Erb on Pg. 20.

* `calibrated_airspeed.fcn`
> computes calibrated airspeed in US units given a differential pressure for subsonic conditions. Calibrated airspeed is the airspeed based on true differential pressure measurements with respect to sea level conditions. See Eqn C65 in "Pitot-Statics and the Standard Atmosphere" by Erb.

* `crop_IMU_data.fcn`
> crops and computes accel and gyro biases and estimated noise statistics. The function will ask the user crop appropriate time histories of the n580 and FMUR when the aircraft is motionless.

* `dense_alt.fcn`
> computes the density altitude based on static pressure and temperature. This model is based on the standard atmosphere (troposphere below 36089.24' and stratosphere above 36089.24'). See Pitot Statics and the Standard Atmosphere by Erb Pg.21.

* `equivalent_airspeed.fcn`
> Computes equivalent airspeed in US units given a differential and ambient pressure for subsonic conditions. Equivalent airspeed is the airspeed based or differential pressure measurements with respect to density sea level conditions. See Eqn C49 in "Pitot-Statics and the Standard Atmosphere" by Erb.

* `GPS_SAD.fcn`
> Computes the body fixed uvw air velocities given a North-East-Down velocity solution, North-East-Down wind, and attitude solution.

* `indicated_airspeed.fcn`
> Computes indicated airspeed in US units given a differential pressure for subsonic conditions. Indicated airspeed is the airspeed based or differential pressure measurements that include sensor errors with respect to sea level conditions. See Eqn C65 in "Pitot-Statics and the Standard Atmosphere" by Erb.

* `LP_15smooth.fcn`
> Applies a 15 point digital low pass Spencer filter. See Equations 2.13 & 2.17 in Flight Vehicle System Identification by Jategaonkar.

* `LP_21smooth.fcn`
> Applies a 21 point digital low pass Spencer filter. See Equations 2.13 & 2.17 in Flight Vehicle System Identification by Jategaonkar.

* `ndiff_signal.fcn`
> Numerically differentiates a signal using a user specified method. These methods include forward differentiation, digital low pass filter + forward or central differentiation, frequency domain filter + forward differentiation, or total variation denoising + forward differentiation.The default method is to use a 15 point Spencer filter and a forward differentiation method. Default is to assume the timestep is 0.01 s.

* `Opt_LP.fcn`
> Applies a low pass filter for a given signal in the time domain as described in Morelli & Klein Section 11.2.3. 

* `press_alt.fcn`
> Computes the pressure altitude based on static pressure. This model is based on the standard atmosphere (troposphere below 36089.24' and stratosphere above 36089.24'). See Pitot Statics and the Standard Atmosphere by Erb Pg.20.

* `sutherland.fcn`
> computes the dynamic viscosity (mu) for air given a temperature and using sutherlands law. If the input tmperature is above 1000K then will use a modified law to compute viscosity.

* `theils_inequality.fcn`
> computes Theil's inequality coefficient for two signals of the same length. A value close to zero means the two signals are correlated. A value less than .3 is a good indication that the system values are correlated.

* `true_airspeed.fcn`
> Computes true airspeed in US units given a differential ambient pressure and density for subsonic conditions. See Eqn C48 in "Pitot-Statics and the Standard Atmosphere" by Erb.

