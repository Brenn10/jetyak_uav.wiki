# Preparation
Prior to deploying this system, you must ensure that the entire system is initialized. In the steps [Preparing the Drone](Preparation#preparing-the-drone) and [Preparing the Jetyak](Preparation#preparing-the-jetyak) you will boot up the system and check that the system is running properly.
## Preparing the Drone
The drone must be prepared by turning on the full system and connecting to a wireless network.
1. Insert a TD47 or TD48 Intelligent battery into the battery compartment on the underside of the drone. The battery is keyed and will only fit in in one orientation.
2. Press the circular button on the battery twice, holding on the second press until you hear a chirp and the light above the battery flashes once.
3. The drone is now powered on.
4. Connect a mini HDMI cable to the computer on top of the drone. and connect it to a monitor. 
5. Plug a USB mouse and keyboard into the USB ports on the side of the computer.
6. Press the power button on the top of the computer once and wait for the monitor to show the login screen.
7. Log into the computer.
8. Power on a high power Wifi router.
9. Connect the computer aboard the UAV to the wifi network.
10. Run `ifconfig` and write down the IP address of the computer.
11. Open two terminals.
12. In the first terminal, call `sudo -s`.
13. As root in the first terminal, call `roslaunch jetyak_uav_utils visionAndSDKM.launch`
  * If this fails, open an issue on this repository.
14. In the second terminal, call `roslaunch jetyak_uav_utils m100_controller.launch`
  * If this fails, open an issue on this repository.
15. Flip the switch on the back of the UAV controller to _F_.
15. Flip the switch labeled _AUTOPILOT_ on the UAV controller.
16. You should receive a message saying _Flight Control Obtained_
  * If this fails, open an issue on this repository.
## Preparing the Jetyak
1. Place the jetyak in the water.
2. Press the power button on the inside of the jetyak, underneath the joystick on the starboard side.
3. Flip the switch marked _POWER_.
4. Press the button marked _ARM_ and hold until you hear a chirp and the light under the button becomes stops flashing.
5. Turn on the remote controller and flip all switches toward yourself until there is no longer a switch warning. 
6. Place the landing pad over the Jetyak's cockpit, with the side marked _Front_ facing toward the bow.
7. Fit the two pieces of wood snugly over the lip around the cockpit.
8. Tighten the screws that go through the wood and under the lip by hand until they no longer turn easily.
9. Hold the boat in place and throttle up using the left joystick then throttle down.
  * If the boat did not throttle up, open an issue on this repository.
# Configuration
In this section, you will set parameters that are used by the system for control and position estimation. In [Positioning and Setup]() you will setup the relative placement of the UAV on the ASV and initialize controller parameters. In (Camera Calibration), you will calibrate the camera to accurately register tag positions. In (Communications)[], you will ensure that all parts of the system are communicating with one another.
## Positioning and Setup
1. Follow steps 1-7 of (Preparing the Drone)[] to start the drone and computer.
2. Using a second computer, connect over ssh to the UAV's computer.
3. Disconnect the drone computer from the USB keyboard, USB mouse, and monitor.
4. Place the drone on the landing platform in the prefered landing/riding position.
5. Run `rostopic echo /jetyak_uav_vision/filtered_tag`
6. Open jetyak_uav/jetyak_uav_utils/cfg/behaviors.yaml in a text editor.
7. Modify the 
## Camera Calibration
You will use an external tool to complete this task.
1. Print a checkerboard pattern from [here](http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration?action=AttachFile&do=view&target=check-108.pdf) on a sheet of paper.
2. Measure the square side length in millimeters using a caliper or ruler.
3. Start the camera using the steps in [Preparing the Drone](Pre-Deployment#preparing-the-drone)
4. Execute `rosrun camera_calibration cameracalibrator.py --size 8x6 --square <SQUARE_SIZE> image:=/jetyak_uav_vision/dji_camera/image_raw camera:=/jetyak_uav_vision/dji_camera/camera_info`, replacing <SQUARE_SIZE> with the side length.
5. Move the checkerboard around in the frame of the camera until the Calibrate button lights.
  * X: Have you moved the checkerboard to the far right and left and gone up and down the sides?
  * Y: Have you moved the checkerboard to the top and bottom and gone across the top and bottom?
  * Size: Have you moved the checkerboard close to the camera and far away?
6. When done, click the calibrate button and wait until the save button lights up.
7. Click save and name the file in a way that you will recognize it.
8. In `jetyak_uav_utils/cfg/dji_gimbal_cam` replace the current calibration file with your new file.
9. You are done, you may now restart the `visionAndSDKM.launch`

## Communications
1. Plug in the Wifi router.
2. Plug the radio into the USB port on the back to the router.
3. Turn on the router.
4. Connect the UAV over Wifi to the router.
5. Connect a second machine to the router.
6. Run `ssh ubuntu@192.168.1.125` from the second computer on a new terminal.
7. Enter password `ubuntu`.
8. The machines are now connected over wifi and the boat-uav radio connection is established.
