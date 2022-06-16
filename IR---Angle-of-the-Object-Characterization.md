## First step
According to [this tutorial](https://aleksandarhaber.com/noise-reduction-and-calibration-of-distance-sensors-sharp-infrared-sensors/), we know that the behavior of the sensor reading with regard to distance follows this equation:

<p align="center">
<img src = "https://user-images.githubusercontent.com/92234542/174105975-61ff6792-a742-4e7f-9d92-0815043c9647.png" width="100" height="20">

Those images below testify their conclusion. The same behavior happens when we change the angle of the object, as shown in below figures. The polynomial equation fits well for angles 0-50 degrees, and they becomes off when it comes to 60 and 70 degrees.

### 0 Degree
<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/raw_data_graph.png" width="400" height="300" align="left">
<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/estimate_graph_IR.png" width="400" height="300">

where k1 = 10599.39878314 and k2 = -0.91937492

### 10 Degree

<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/angle_of_object/graph/degree_10_gen.png" width="400" height="300" align="left">
<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/angle_of_object/graph/degree_10_est.png" width="400" height="300">

where k1 = 8958.31756603 and k2 = -0.81858459

### 20 Degree

<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/angle_of_object/graph/degree_20_gen.png" width="400" height="300" align="left">
<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/angle_of_object/graph/degree_20_est.png" width="400" height="300">

where k1 = 10802.8758637 and k2 = -0.90763696

### 30 Degree

<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/angle_of_object/graph/degree_30_gen.png" width="400" height="300" align="left">
<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/angle_of_object/graph/degree_30_est.png" width="400" height="300">

where k1 = 12256.5657322 and k2 = -0.95153704

### 40 Degree

<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/angle_of_object/graph/degree_40_gen.png" width="400" height="300" align="left">
<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/angle_of_object/graph/degree_40_est.png" width="400" height="300">

where k1 = 12470.0684827 and k2 = -0.93195211

### 50 Degree

<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/angle_of_object/graph/degree_50_gen.png" width="400" height="300" align="left">
<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/angle_of_object/graph/degree_50_est.png" width="400" height="300">

where k1 = 11981.9479903 and k2 = -0.89389485

### 60 Degree

<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/angle_of_object/graph/degree_60_gen.png" width="400" height="300" align="left">
<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/angle_of_object/graph/degree_60_est.png" width="400" height="300">

where k1 = 11971.15544348 and k2 = -0.90951861

### 70 Degree

<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/angle_of_object/graph/degree_70_gen.png" width="400" height="300" align="left">
<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/angle_of_object/graph/degree_70_est.png" width="400" height="300">

where k1 = 9353.90116377 and k2 = -0.73270896

For different case of angle, the equation gives us different values of k1 and k2. I plotted the graph of k1,k2 corresponding to angles, as shown below:

From the graph, it's no promising to fit any curve to them. Therefore, we came to the second step.

## Second step

In this step, we approached the problem differently. I collected data for different cases of angles from this array [0, 30, 40, 50, 60, 70]. For each angle, I had data for distances within the range of 4-21cm. And for each distance, we recorded 10000 samples. Then we plotted all the data, as shown in below figure:

<p align="center">
<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/Distribution/general.png">

The x-axis shows the sensor reading, and the y-axis shows the density of the sample. This helps us to know the distribution of the reading from the sensor. From left to right, the data is for 21cm to  4cm because the closer the object is to the sensor, the larger value the sensor gives. We decided to go with Gaussian distribution, and use (mean and std) to represent each set of data. 

So for now, we had (mean and std) to represent the data of given distance and angle. Those graphs below shows the overview of all the data we had.

<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/Distribution/new/images/mean_overall_left.png">
<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/Distribution/new/images/std_overall_right.png">

As you can see, data for 60 and 70 degrees are, again, off from the rest. Therefore, in later analysis, we will ignore data for those two angles. 

## Third step
### Surface For the Mean

![](https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/Distribution/new/images/leastSquareMethod-deleted6070/mean/3D_overall_look.png)


<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/Distribution/new/images/leastSquareMethod-deleted6070/mean/0degree.png" width="400" height="300" align="left">
<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/Distribution/new/images/leastSquareMethod-deleted6070/mean/30degree.png" width="400" height="300">

<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/Distribution/new/images/leastSquareMethod-deleted6070/mean/40degree.png" width="400" height="300" align="left">
<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/Distribution/new/images/leastSquareMethod-deleted6070/mean/50degree.png" width="400" height="300">

<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/Distribution/new/images/leastSquareMethod-deleted6070/mean/60degree.png" width="400" height="300" align="left">
<img src = "https://github.com/ptyn7600/Swarm-Robot-USS-2022/blob/main/Data/IR/Distribution/new/images/leastSquareMethod-deleted6070/mean/70degree.png" width="400" height="300">

### Curve For the Standard Deviation







