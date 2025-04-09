### Current Simulation Instructions
#### Installation
Link to F1tenth simulation: https://github.com/f1tenth/f1tenth_gym_ros
1. First go down to the section "Without an NVIDIA gpu" if you are on MacOS or Windows without an   NVIDIA gpu.
2. Follow instructions as in the read me (make sure to clone f1tenth_gym_ros)
3. When running the setup scripts make sure to run them in a separate terminal in the "Launching the Simulation section"
#### Configure Map
Download real F1 tracks to test with here: https://github.com/f1tenth/f1tenth_racetracks
To change the map:
1. In the f1tenth_gym_ros repository, upload the track's png and yaml files.
2. Edit the sim.yaml located in the config folder of the f1tenth_gym_ros repository
  - Change the map_path parameter to reflect the name of track you want to use
  - Edit the starting position and angle of the ego driver to match the track (eyeball it for now)