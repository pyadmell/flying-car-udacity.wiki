# Crazyflie

## Getting Started With the Crazyflie

First things first, we will follow along with Bitcraze's detailed walkthrough to get our crazyflie all set up and ready to fly. Out of the box the crazyflie may not have the most up to date firmware, so we will make sure to follow Bitcraze's guide to making sure our crazyflie is completely up to date.

When following the guide, it's important to make sure we've installed the computer client and the necessary drivers for the antenna, as we will need to use both of these as we further configure the crazyflie and run our backyard flyer script on it.

## Additional Setup

In addition to the setup steps outlined in the walkthrough, we want to configure our crazyflie radio connection to have a bit of a higher bandwidth. This will help to reduce some of the latency on getting information from the crazyflie when we are running the backyard flyer script.

To do so, we will open the client, navigate to Connect, select the Configure 2.0 option and change the bandwidth from 250k to 2M.

## A Note on Perception

The crazyflie is not equipped with GPS and therefore needs alternative means to be able to know its position information. The FlowDeck enables the crazyflie to determine position, however it does pose a few limitations that will need to be considered when controlling the crazyflie with the backyard flyer script.

With the FlowDeck, the Crazyflie uses optical flow to measure velocity to be used for a position estimate. This will drift over time, so the crazyflie may not be capable of doing very long straight flight segments when flying autonomously. This also means it doesn't really have an absolute frame of reference, which means it flies in a local XYZ frame, not an NED frame. In short, this means that when flying the backyard flyer, a 1m change North, will really just be a 1m change forward from the initial position and heading. This is the same for all subsequent commands (e.g. a 1m change E won't necessarily go E, but will go to the right 1m).

What was altitude is now height above the ground as the crazyflie uses a small laser range finder to determine its height above the ground. This results in 2 behaviors of importance. First, the sensor doesn't have unlimited range, therefore it is possible to fly "too high", being above the sensor's range and no longer being able to get good information. Second, it means that the crazyflie will follow the contours of the environment, meaning if we command a height of 1m but have the path go over a table, the crazyflie will increase it's height above the ground such that it is 1m above the table (its local perception of the ground).

## Backyard Flyer Modifications

Just like with the Intel Aero and the simulator, the crazyflie is also able to be controlled (to an extent) through the Udacidrone API.

We will need to make the following modifications to our backyard flyer script to be able to control our crazyflie:

```python
    update the connection
    modify arming and disarming flow
    update waypoints
    update takeoff target altitude
    update waypoint acceptance thresholds
```

0. Upgrade udacidrone

You'll want to make sure you have the latest version of udacidrone. You can install the latest version by activating your virtual environment and then doing a pip install -U git+https://github.com/udacity/udacidrone.git

1. Update Connection

The crazyflie's default firmware uses it's own communication protocol, Crazy RealTime Protocol (CRTP), instead of Mavlink, therefore we will need to change to using the CrazyflieConnection that can be found in Udacidrone starting with version 0.3.0 (NOTE: you may have to update your version of Udacidrone).

    0. add an import for CrazyflieConnection

```python
from udacidrone.connection import CrazyflieConnection
```
    1. At the bottom of the backyard_flyer.py script, we will replace our connection object

```python
# replace 
conn = MavlinkConnection('tcp:{0}:{1}'.format(args.host, args.port))

# with
conn = CrazyflieConnection('radio://0/80/2M')
```

This will create a connection to the crazyflie. The input string is the URI of the crazyflie, which is defined as a string formated as 'radio://interface id/interface channel/interface speed. For our setup, we have kept the default interface id and interface channel, but have increased the speed from the default value of 250K to 2M. Each of these values can be adjusted through the crazyflie desktop client. In an area with multiple crazyflie's flying around, it is best to change the interface id and channel to make sure each crazyflie is unique.

2. Modify Arming and Disarming

The idea of being armed or in guided mode does not exist with the crazyflie, therefore we will need to modify those parts of the flow of the script. Even more generally, the concept of state for the crazyflie is very different than what is used with the simulator or with PX4. As a result, the state_callback() callback will never be called! Since the state callback was responsible for takeoff transition, we will need to modify another one of the callbacks to handle that purpose.

Arming / Takeoff

We will choose to augment the local position callback with code needed to be able to issue the takeoff command as needed, by adding the following code to the top of the callback:

```python
def local_position_callback(self)

    if self.flight_state == States.MANUAL:
        self.takeoff_transition()

    ...
```

Once the first local position message is received the takeoff command will be issued, since the drone starts in the MANUAL state. Note that we've made the takeoff altitude much smaller than what was used in the simulator since we will be flying in an indoor environment.

Disarming / Ending Mission

The same problem exists at the other end of the flight; with no armed and guided information, we don't know when to consider the flight complete and the mission over. Instead we will use the landing condition as the end of the flight. To do this, we will REPLACE velocity_callback() with the following:

```python
def velocity_callback(self):
    if self.flight_state == States.LANDING:
        if abs(self.local_position[2] < 0.01):
            self.manual_transition()
```

We will still use the manual transition function as it contains all the code to consider the flight as completed and stop the connection and the script.

3. Update Waypoints

In the simulator, we had the ability to reset our "zero" position for the world to our current position, allowing us to command a 10 meter box with fairly straightforward commands. This is not possible with the crazyflie, so we will modify the coordinates of the box to take into account the position of the drone at takeoff (when the box coordinates are created). To do this, we will modify calculate_box() to be:

```python
def calculate_box(self):
    cp = self.local_position
    cp[2] = 0
    local_waypoints = [cp + [1.0, 0.0, 0.5], cp + [1.0, 1.0, 0.5], cp + [0.0, 1.0, 0.5], cp + [0.0, 0.0, 0.5]]
    return local_waypoints
```

Notice we've set each of the coordinates to simply be shifted by the current position of the crazyflie when the calculate box function is run. Also notice, since we are flying out crazyflie inside, we have changed the coordinates to be a much smaller box, here a 1m box at an altitude of 0.5m.

4. Update Takeoff Target Altitude

For that same safety reason, we've also changed the target_altitude in the takeoff transition to match the 0.5m flight altitude for the box. If you have your own crazyflie and are planning to fly it indoors, we highly recommend changing the size of your box to make sure it can fly comfortably in the space you are using!

5. Update Waypoint Acceptance Thresholds

When flying the backyard flyer in the simulator, the box was 10 meters on each side, so an acceptance threshold for a waypoint of 1 meter was reasonable. Now that we've reduced the box size to something more appropriate for inside (e.g. 1 meter on a side), we need to update the acceptance thresholds for waypoints to ensure the drone doesn't preemptively transition from one waypoint to another.

In the local_position() callback, you can change the waypoint acceptance threshold by changing the following line:

```python
def local_position_callback(self):
    ...
    # change this line:
    if np.linalg.norm(self.target_position[0:2] - self.local_position[0:2]) < 1.0:
        ...

    # to this line:
    if np.linalg.norm(self.target_position[0:2] - self.local_position[0:2]) < 0.2:
        ...
```

You may find you also need to change it for the acceptance on velocity to trigger than landing transition:

```
def local_position_callback(self):
    ...
    # change this line:
    if np.linalg.norm(self.local_velocity[0:2]) < 1.0:
        ...

    # to this line:
    if np.linalg.norm(self.local_velocity[0:2]) < 0.5:
        ...
```

Note here we've adjusted the threshold to 0.2 meters for waypoints and 0.5 m/s for landing. You may find you need to play around with that threshold based on the size of the box you are flying.
Flying!

And now we are ready to fly our crazyflie! To run the script we will:

    0. Plug in the crazyflie and set it on the ground, with the front pointed in the desired direction. This starting position is the bottom left hand corner of our box, so we will make sure to point it towards our open space designated for flying.

    1. Plug in the Crazyradio into the computer

    2. Make sure you're in the fcnd workspace, and then run the script, python backyard_flyer.py

    3. We will see the connection complete, a short pause (this is for the sensors to calibrate) and then the crazyflie should takeoff and complete the mission!

Having played around with the crazyflie and flying it with the phone control, we know it is definitely not the easiest of drones to fly. Using the crazyflie desktop client, the radio and a game controller is one way to get a better level of control on the crazyflie. For another way, we have written a script to allow for keyboard control of the crazyflie, using the same controls from the simulator.

Bitcraze has a python API for the crazyflie that we've leveraged to be able to provide a method of much better control over the crazyflie than the mobile app does.

Below is the code for the script:

"""
This script contains a keyboard controller using the MotionCommander.

Info on API element used:
https://github.com/bitcraze/crazyflie-lib-python/blob/master/cflib/positioning/motion_commander.py

```python
import logging
from pynput import keyboard

import cflib.crtp
from cflib.crazyflie.syncCrazyflie import SyncCrazyflie
from cflib.positioning.motion_commander import MotionCommander

URI = 'radio://0/80/2M'  # ENSURE THIS MATCHES YOUR CRAZYFLIE CONFIGURATION

# Only output errors from the logging framework
logging.basicConfig(level=logging.ERROR)


class KeyboardDrone:

    def __init__(self, mc):
        self.mc = mc

        self.velocity = 0.75
        self.ang_velocity = 120

        self.sleeptime = 0.5
        # self.max_hight = 0.8
        # self.hight = 0.0
        print('Press u for taking off!')

    def on_press(self, key):

        if key.char == 'w':
            self.mc.start_forward(self.velocity)

        if key.char == 'u':
            self.mc.take_off(0.3)

        if key.char == 's':
            self.mc.start_back(self.velocity)

        if key.char == 'a':
            self.mc.start_left(self.velocity)

        if key.char == 'd':
            self.mc.start_right(self.velocity)

        if key.char == 'c':
            self.mc.start_down(self.velocity)

        if key == keyboard.Key.space:
            self.mc.start_up(self.velocity)

        if key.char == 'l':
            print('Kill engines')
            return False

        if key.char == 'q':
            self.mc.start_turn_left(self.ang_velocity)

        if key.char == 'e':
            self.mc.start_turn_right(self.ang_velocity)

    def on_release(self, key):
        self.mc.stop()


if __name__ == '__main__':

    cflib.crtp.init_drivers(enable_debug_driver=False)

    with SyncCrazyflie(URI) as scf:
        # We take off when the commander is created
        mc = MotionCommander(scf)

        drone = KeyboardDrone(mc)

        with keyboard.Listener(on_press=drone.on_press, on_release=drone.on_release) as listener:
            listener.join()
```

We've saved the script as keyboard_control.py. In addition to requiring that the proper drivers have been installed, it requires the following python dependencies:

    cflib - the crazyflie python API

Flying

To use the script to control the drone over the keyboard:

    0. power on the crazyflie and set it on a level surface

    1. plug in the crazyradio PA to the computer

    2. ensure the URI string in the script appropriately matches the interface id, channel and speed parameters for the crazyflie

    3. run the script, python keyboard_control.py

    4. enjoy flying with ease!


