The `data_n580` data structure crops and converts the measurement data from the `.n580` data structure into the aircraft body frame and US units.



   data_n580: data structure formatted n580 data

       .t_GNSS_start_end: starting and ending GNSS times

       .i_n580_raw_se: starting and ending raw time series index

       .i_n580_filt_se: starting and ending filtered time series index

       .t_raw: time vector associated with "raw" n580 data

       .t_filt: time vector associated with "filtered" n580 data

       .phi: roll angle (deg)

       .theta: pitch angle (deg)

       .psi: heading (deg)

       .p: body fixed x angular velocity in deg/s

       .q: body fixed y angular velocity in deg/s

       .r: body fixed z angular velocity in deg/s

       .ax: body fixed x acceleration in ft/s^2

       .ay: body fixed y acceleration in ft/s^2

       .az: body fixed z acceleration in ft/s^2

       .easting: position east of initial position in feet

       .northing: position north of initial position in feet

       .PHI_PSI_H: latitude-longitude-altitude (MSL) in deg and ft

       .PHI_PSI_H_std: latitude-longitude-altitude (MSL) standard deviation in deg and ft

       .V: north-east-down inertial velocity in ft/s

       .Velocity_i: total inertial velocity ft/s