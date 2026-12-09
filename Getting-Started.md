To get started, download this toolbox and add the folder of functions to your MATLAB [path](https://www.mathworks.com/help/matlab/ref/pathtool.html).

To read in data, call the `read_flight_test_data.fcn`. This function will ask for the `.mat` file from the FMU-R as well as the attitude, nav, position, and velocity `.csv` files from the n580. Finally this function will ask the user to to crop / align the FMUR/n580, plot, and save the data.

`>> test_data = read_flight_test data;`

The command line will look like this:

<img width="460" height="241" alt="image" src="https://github.com/user-attachments/assets/42c21108-5ff1-4cc6-983e-77fcd24b797f" />
