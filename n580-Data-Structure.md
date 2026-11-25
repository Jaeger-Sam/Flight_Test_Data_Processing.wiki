The `.n580` data structure has four substructures that are separated into "filtered" and "raw" data. The "filtered" data includes the fused GNSS-INS PNT solution from the n580's onboard EKF. The "raw" data includes IMU measurements and attitude estimates from the n580. Note that the timing between the two sets of data isn't the same.


       .n580 - data from the Honeywell n580
           .raw_headers: 
               string of raw data column headers
           .raw 
               matrix of raw data (time, attitude, accel, gyro)
           .filt_headers: 
               string of filter data column headers
           .filt: 
               matrix of time, position, velocity, solution of filtered data

