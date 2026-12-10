Welcome to the Flight_Test_Data_Processing wiki!

This toolbox includes various MATLAB functions to process flight test data from the [Bolder Flight Systems FMU-R](https://github.com/bolderflight/spaaro) and [Honeywell n580](https://www.honeywellaerospace.com/us/en/products-and-services/products/navigation-and-sensors/navigation-systems/hguide-n580-inertial-navigation-system) systems. This toolbox is built around flight testing of the Ultra Stick 120 (named IBIS) that was conducted at the University of Minnesota...

<img src="https://github.com/user-attachments/assets/e33af8e0-0186-4aab-84fb-e5c94d65a650" alt="IBIS" style="width:25%; height:auto;">

 At a high level the toolbox includes the following functionality:
* Reading, aligning, cropping, plotting, and saving FMU-R and n580 data. 
* Filtering and differentiation functions.
* Airspeed and altitude conversions. 
* Air data calibration from GPS.
* Aircraft system identification using regression (ordinary and total least-squares) and output-error methods.


The primary sections of the toolbox wiki are divided into the following pages...
* Data processing
* Data structures
* System identification
* Supporting functions

This toolbox complements the [flight simulator](https://github.com/Jaeger-Sam/FlightSim) implemented in MATLAB. A few of the data processing functions as well as system identification functions rely functions in the simulator toolbox. Additionally the some of processed data structures have the same format as the output data structure from the simulator. 

Coming soon!
Flight test data can be found here.


