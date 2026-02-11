# Vehicle Simulations

These repos include simulation tools for vehicle behaviors which include lateral and longitudinal dynamic models, controllers, and sensor simulations.

<p align="center">
<img src="Images/VehicleSimulations.png" alt="EDatabases_IVSG_DB" width="500" height="250" title="Vehicle Simulations title image"/> <br>
</p>

What this repo does NOT include would be simulations of MANY vehicles together (e.g. more than 2 to 3), which is in the Traffic Simulation area. It also does not include methods to collect data (Field Data Collection) or to extract information from sensor feeds (Feature Extraction). Please see these other repo "hubs" for such codes.

***

<!-- TABLE OF CONTENTS -->
# Table of Contents
<details open>
  <summary> Click to see/unsee </summary>

  <ol>
    <li>
      <a href="#Plotting-Tools">Plotting Tools</a> 
      Examples showing how to plot vehicle trajectories quickly in MATLAB, etc.
    </li>
    <li>
      <a href="#Parameter-Sets">Parameter Sets</a> 
      These are pi parameters, dimensioned parameters, etc mostly for the bicycle model but as well for tire models and roll models of vehicle chassis dynamics
    </li>
    <li>
      <a href="#Chassis-Models">Chassis Models</a> 
      These are examples in MATLAB, Simulink, Python, etc. of the bicycle model (2DOF linear model), bicycle model with velocity changes 
      (3DOF linear time-varying), the 7DOF model, the kinematic vehicle model, etc.
    </li>
    <li>
      <a href="#Skid-steer-models">Skid-steer models</a> 
      These are models for ground robots that are based on skid-steering.
    </li>
    <li>
      <a href="#Powertrain-Models">Powertrain Models</a> 
      These are models that relate driver inputs to torque outputs, primarily for the combustion engines and electric powertrains.
    </li>
    <li>
      <a href="#Driver-Models">Driver Models</a> 
      These are models for lateral and longitudinal control of the vehicle. These include MATLAB, Simulink, and Python implementations of the longitudinal models such as GM's model series, the car following models, etc. It also includes lateral steering models such as the IDM lane-following models, MacAdam model, the pure-pursuit driver model, the Steeds model, the lever-arm model, the Pipe's model. Note: feedback controllers such the LQR model and MPC models are kept separately (below).
    </li>
    <li>
      <a href="#Vehicle-based-sensor-simulation-tools">Vehicle-based sensor simulation tools</a> 
      CARLA, Gazebo, and similar tools that "predict" sensor outputs of a vehicle for a given environmental situation. For CARLA, this includes how to simulate a vehicle along a road and collect sensor information after a scenario is created. Note: the creation of environments for import into CARLA is NOT part of this code set; one would find this import of road info into CARLA at the "Driving Simulation" repo area since this involves the creation of a simulation environment, NOT the study of vehicle chassis dynamics or chassis-based sensing. 
    </li>
    <li>
      <a href="#Friction-and-Tire-Estimators">Friction and Tire Estimators</a> 
      - various methods and examples to estimate road friction and tire parameters. 
    </li>
    <li>
      <a href="#State-Estimators">State Estimators</a> 
      - estimators of vehicle state, other than tire parameters (mass for example).
    </li>
    <li>
      <a href="#Controllers">Controllers</a> 
      - this is LQR, LQG, state-feedback, and MPC control methods for longitudinal and lateral control. In essence, these are "advanced" driver models that humans would not be able to do because their dynamics are fast, they are using preview data not available to humans, or are using statistical information that normal humans would not know.
    </li>
    <li>
      <a href="#Project-scale-examples-of-vehicle-simulations">Project-scale examples of vehicle simulations </a> 
      - these are project repos that show examples using the above tools to finish major projects.
    </li>


  </ol>
</details>

<a href="#Vehicle-Simulations">Back to top</a>


***
# Plotting Tools

<!-- Plotting Tools -->
<details closed> 
  <summary> Click to see/unsee </summary>
  <ul>
      <li>
      <a href="https://github.com/ivsg-psu/VehicleSimulations_VehiclePlotting_PlotTire">
         VehicleSimulations_VehiclePlotting_PlotTire
      </a>
      <br>
      A repo to plot a single tire with increasing complexity, in 2D and 3D forms.
    </li>
      <li>
      <a href="https://github.com/ivsg-psu/VehicleSimulations_VehiclePlotting_PlotVehicle">
         VehicleSimulations_VehiclePlotting_PlotVehicle
      </a>
      <br>
      A repo for plotting vehicle representations for animations and visualizations, in 2D and 3D forms.
    </li>
    <li>
      <a href="https://github.com/ivsg-psu/VehicleSimulations_VehiclePlotting_3DVehiclePlotting/wiki">
      VehicleSimulations_VehiclePlotting_3DVehiclePlotting
      </a>
      <br>
      A toolset to create and plot vehicles in 3D, in MATLAB.
    </li>
    <li>
      <a href="https://github.com/ivsg-psu/VehicleSimulations_VehiclePlotting_FlatVehiclePlottingExample/wiki">
      VehicleSimulations_VehiclePlotting_FlatVehiclePlottingExample
      </a>
      <br>
      Shows an example of plotting vehicle states in MATLAB using flattened vehicle top-down 2D view.
    </li>
  </ul>
</details>

<a href="#Vehicle-Simulations">Back to top</a>

***
# Parameter Sets
<!-- Parameter Sets -->
<details closed> 
  <summary> Click to see/unsee </summary>
  <ul>
    <li>
      <a href="https://github.com/ivsg-psu/VehicleSimulations_ParameterSets_AveragePassengerVehicleChassisParameters/wiki">
      VehicleSimulations_ParameterSets_AveragePassengerVehicleChassisParameters
      </a>
      <br>
      Code that analyzes nearly 900 vehicle data sets to estimate the average chassis parameters for a passenger vehicle. This is a script that calculates a database of vehicle parameters, putting the results in a "vehicle" structure that is indexed. It then uses this data to calculate the average vehicle behavior, showing that dimensionless pi-parameters give normal distributions whereas dimensioned parameters do not. When performing distributions, it checks for outliers as well as replicated data, and can optionally remove these. It combines approximately 100 vehicle parameters found in literature up to 2002, as well as the NHTSA dataset which is about 900 vehicle parameter sets.
    <br>
    <img src="Images/VehicleSimulations_ParameterSets_AveragePassengerVehicleChassisParameters.jpg" width="560" height="380">
    </li>
    <li>
      <a href="https://github.com/ivsg-psu/VehicleSimulations_ParameterSets_DerivationOfPlatoonFormationBreakEven/wiki">
      VehicleSimulations_ParameterSets_DerivationOfPlatoonFormationBreakEven
      </a>
      <br>
      Derivation of distance ratio pi parameters for break-even point for platoon formation. This shows how the distance ratio pi parameters fall out of the platooning analysis of energy savings.
    </li>
  </ul>
</details>

<a href="#Vehicle-Simulations">Back to top</a>


# Chassis Models
<!-- Chassis Models -->
<details closed> 
  <summary> Click to see/unsee </summary>
  <ul>
    <li>
      <a href="https://github.com/ivsg-psu/VehicleSimulations_ChassisModels_P1sims">
      VehicleSimulations_ChassisModels_P1sims
      </a>
      <br>
      This is a clone copy of the P1 codes from Prof. Craig Beal at Bucknell.
      <br>      
    </li>
    <li>
      <a href="https://github.com/ivsg-psu/VehicleSimulations_ChassisModels_VDClass">
      VehicleSimulations_ChassisModels_VDClass
      </a>
      <br>
      This is the class library holding all basic forms of chassis models including bicycle model and dual track model, and both MATLAB and Simulink implementations.
      <br>      
    </li>
    <li>
      <a href="https://github.com/ivsg-psu/VehicleSimulations_ChassisModels_SimpleBicycleModel/wiki">
      VehicleSimulations_ChassisModels_SimpleBicycleModel
      </a>
      <br>
      Code for the simple bicycle model in MATLAB / Simulink including state-space, transfer function, and all-integrator forms with linear tire model
      <br>
      <img src="Images/VehicleSimulations_ChassisModels_SimpleBicycleModel.png" height="500" width="905" >
    </li>
    <li>
      <a href="https://github.com/ivsg-psu/VehicleSimulations_ChassisModels_IntegratorModelWithSpeedVariation/wiki">
      VehicleSimulations_ChassisModels_IntegratorModelWithSpeedVariation
      </a>
      <br>
      Code that is an extension of the above simple bicycle model to include longitudinal dynamics. Basically, it removes the state-space model and transfer function models and adds the ability to specify longitudinal acceleration, which is then integrated to give longitudinal velocity as the time-varying term.
      <br>
      <img src="Images/VehicleSimulations_ChassisModels_IntegratorModelWithSpeedVariation.png" height="450" width="905" >
    </li>
    <li>
      <a href="https://github.com/ivsg-psu/VehicleSimulations_ChassisModels_TractorTrailerBackup/wiki">
      VehicleSimulations_ChassisModels_TractorTrailerBackup
      </a>
      <br>
       A repository of codes for tractor-trailer backup simulations.
      <br>
    </li>

  </ul>
</details>

<a href="#Vehicle-Simulations">Back to top</a>


# Skid-steer models
<!-- Skid-steer models -->
<details closed> 
  <summary> Click to see/unsee </summary>
  <ul>
    <li>
      References
     <br>
      <a href="https://www.sciencedirect.com/science/article/abs/pii/S0022489808000189">
      Laura R.Ray, Devin C.Brande, James H.Lever, (2009) "Estimation of net traction for differential-steered wheeled robots". Journal of Terramechanics. Vol 46, Is. 3, June. P. 75-87
      </a>
      <br>
    </li>

  </ul>
</details>
<a href="#Vehicle-Simulations">Back to top</a>

# Powertrain Models
<!-- Powertrain Models -->
<details closed> 
  <summary> Click to see/unsee </summary>
  <ul>
    <li>
      <a href="https://github.com/ivsg-psu/VehicleSimulations_ChassisModels_TractorTrailer_WillansLineFuelEconomy/wiki">
      VehicleSimulations_ChassisModels_TractorTrailer_WillansLineFuelEconomy
      </a>
      <br>
      Simulink model for simple vehicle road load model with Willans Line fuel consumption prediction.
    </li>
    <li>
      <a href="https://github.com/ivsg-psu/VehicleSimulations_ChassisModels_TractorTrailer_EngineMapPlusPerfectShiftingFuelEconomy/wiki">
      VehicleSimulations_ChassisModels_TractorTrailer_EngineMapPlusPerfectShiftingFuelEconomy
      </a>
      <br>
      Simulink model for simple vehicle road load model, gear map based on wheel speed and torque, BSFC map.
    </li>
    <li>
      References
     <br>
      <a href="https://ieeexplore.ieee.org/document/9036118">
      "A Realistic Simulation Testbed of a Turbocharged Spark-Ignited Engine System: A Platform for the Evaluation of Fault Diagnosis Algorithms and Strategies", Control Systems Magazine, April 2020
      </a>
      - a great article and tutorial on how to model and diagnose engine systems.
      <br>
    </li>
   
  </ul>
</details>

<a href="#Vehicle-Simulations">Back to top</a>



# Driver Models
<!-- Driver Models -->
<details closed> 
  <summary> Click to see/unsee </summary>
  <ul>
    <li>
      <a href="https://github.com/ivsg-psu/VehicleSimulations_DriverModels_SimpleLookAheadDriverModels/wiki">
      VehicleSimulations_DriverModels_SimpleLookAheadDriverModels
      </a>
      <br>
      <img src="Images/VehicleSimulations_DriverModels_SimpleLookAheadDriverModels.png" height="500" width="1000">
      <br>
      Path tracking shows expected overshoot behavior:
      <br>
      <img src="Images/Square_Wave_Tracking.jpg" height="210" width="280">
    </li>
  </ul>
</details>

<a href="#Vehicle-Simulations">Back to top</a>

# Vehicle-based sensor simulation tools
<!-- Vehicle-based sensor simulation tools -->
<details closed> 
  <summary> Click to see/unsee </summary>
  <ul>
    <li>
    Need a repo.
    </li>
  </ul>
</details>

<a href="#Vehicle-Simulations">Back to top</a>


# Friction and Tire Estimators
<!-- Friction and Tire Estimators -->
<details closed> 
  <summary> Click to see/unsee </summary>
  <ul>
      <li>
      <a href="https://github.com/ivsg-psu/VehicleSimulations_FrictionAndTireEstimators_TireRadiusEstimation/wiki">
      VehicleSimulations_FrictionAndTireEstimators_TireRadiusEstimation
      </a>
      <br>
      Algorithms and sample test data to determine vehicle tire radius.
      <br>
    </li>
    <li>
      Aligning Moment Inversion
      <br>
      Simulink model for estimating tire friction by inversion of the aligning moment. (See: VehicleSimulations_ProjectExamples_NSFForgetfulDatabases)
      <br>
     <img src="Images/Friction_Estimator_Model.png" height="250" width="900" >
    </li>
  </ul>
</details>

<a href="#Vehicle-Simulations">Back to top</a>


# State Estimators
<!-- State Estimators -->
<!-- details closed> 
  <summary> Click to see/unsee </summary>
  <ul>
    <li>
      Simulink model to estimate vehicle states
      <br>
      <img src="https://github.com/ivsg-psu/VehicleSimulations_ProjectExamples_NSFForgetfulDatabases/blob/master/Pictures/Vehicle_States.png" height="430" width="905" >
    </li>
  </ul>
</details -->

<a href="#Vehicle-Simulations">Back to top</a>


# Controllers
<!-- Controllers -->
<details closed> 
  <summary> Click to see/unsee </summary>
  <ul>
    <li>
      <a href="https://github.com/ivsg-psu/VehicleSimulations_Controllers_LongitudinalVelocityLimits">
      VehicleSimulations_Controllers_LongitudinalVelocityLimits
      </a>
      <br>
     This repo maintains the code to plan longitudinal speed profiles given previewed information about road geometry(curvature and grade) and friction conditions. This code was used for the publication:  <a href="https://ieeexplore.ieee.org/document/9564602"> L. Gao, C. Beal, D. Fescenmyer and S. Brennan, "Analytical Longitudinal Speed Planning for CAVs with Previewed Road Geometry and Friction Constraints," 2021 IEEE International Intelligent Transportation Systems Conference (ITSC), 2021, pp. 1610-1615, doi: 10.1109/ITSC48978.2021.9564602.</a>
    </li>
    <li>
      <a href="https://github.com/ivsg-psu/VehicleSimulations_Controllers_ModelPredictiveControl">
      VehicleSimulations_Controllers_ModelPredictiveControl
      </a>
      <br>
      A repository of code for MPC basics and MPC path tracking controller. 
    </li>
    <li>
      <a href="https://github.com/ivsg-psu/VehicleSimulations_Controllers_MPC_on_RPi_4B/wiki">
      VehicleSimulations_Controllers_MPC_on_RPi_4B
      </a>
      <br>
      A repository of code showing how to implement MPC on a Raspberry Pi 4B processor. 
    </li>
    <li>
      <a href="https://github.com/ivsg-psu/VehicleSimulations_Controllers_LongitudinalControlViaCarFollowingModel">
      VehicleSimulations_Controllers_LongitudinalControlViaCarFollowingModel
      </a>
      <br>
      This repo details some car following models for vehicle longitudinal control especially in traffic.
    </li>
  </ul>
</details>

<a href="#Vehicle-Simulations">Back to top</a>


# Project-scale examples of vehicle simulations
<!-- Controllers -->
<details closed> 
  <summary> Click to see/unsee </summary>
  <ul>
    <li>
      <a href="https://github.com/ivsg-psu/VehicleSimulations_ProjectExamples_NSFForgetfulDatabases/wiki">
      VehicleSimulations_ProjectExamples_NSFForgetfulDatabases
      </a>
      <br>
      This is the vehicle simulation code for the NSF Forgetful Database project, demonstrating vehicle chassis simulations, driver simulations, queries to databases, friction factors within chassis dynamics, nonlinear tire models, and friction estimation.
      <br>
      <img src="Images/VehicleSimulations_ProjectExamples_NSFForgetfulDatabases.png"  height="340" width="905" >
    </li>
    <li>
      <a href="https://github.com/ivsg-psu/VehicleSimulations_ProjectExamples_HighSpeedOffroadVehicle">
      VehicleSimulations_ProjectExamples_HighSpeedOffroadVehicle
      </a>
      <br>
      This is the core repo for the High-Speed Off-road Vehicle (HSOV) work, using the 1/5 scale RC vehicle.
      <br>
    </li>

  </ul>
</details>

<a href="#Vehicle-Simulations">Back to top</a>
