# MyCobot 320

[toc]

## Python API guide

An API (Application Programming Interface) provides predefined functions. Import the API library at the start of your program as shown below; the example will not run without it:

```python
# Example
from pymycobot import MyCobot320

mc = MyCobot320('COM3', 115200)

# Gets the current angle of all joints
angles = mc.get_angles()
print(angles)

# Set 1 joint to move to 40 and speed to 20
mc.send_angle(1, 40, 20)
```

### 1. System status

#### 1.1 `get_system_version()`

- **Function:** Read the Pico firmware version.
- **Returns:** `float` Pico firmware version.

#### 1.2 `get_atom_version()`

- **Function:** Read the end-effector Atom firmware version.
- **Returns:** `float` Atom firmware version.

#### 1.3 `get_basic_version()`

- **Function:** Read the M5 base firmware version.
- **Returns:** `float` Base firmware version.

#### 1.4 `get_reboot_count()`

- **Function:** Read the restart count since the firmware was flashed.
- **Returns:** `int` Restart count.

### 2. Robot status and control

#### 2.1 `power_on()`

- **Function:** Power on the arm and enable communication with the Atom.
- **Returns:** `1` — Powered on

#### 2.2 `power_off()`

- **Function:** Power off the arm.
- **Returns:** `1` — Powered off

#### 2.3 `is_power_on()`

- **Function:** Check whether the arm is powered on.
- **Returns:**
  - `1` — Powered on
  - `0` — Powered off
  - `-1` — Error

#### 2.4 `release_all_servos(data=None)`

- **Function:** Release all joints.
- **Parameters:**
  - `data(int | None)` (optional): Joint release mode. Damping is enabled by default; `1` disables it.
- **Returns:** `1` — Released

#### 2.5 `is_controller_connected()`

- **Function:** Check whether communication with the Atom is established.
- **Returns:**
  - `1` — Connected
  - `0` — Not connected
  - `-1` — Error

#### 2.6 `get_error_information()`

- **Function:** Read the arm's motion error.
- **Returns:**
  - `0` — No motion error
  - `1`–`6` — The corresponding joint exceeded its limit
  - `16`–`19` — Collision protection triggered
  - `32` — No inverse kinematics solution
  - `33`–`34` — No adjacent solution for linear motion
  - `-1` — Read failed

#### 2.7 `read_next_error()`

- **Function:** Read the communication and servo status of each joint.
- **Returns:**
  - `list` Status of the six joints.
  - `0` — No fault
  - `1` — Communication lost
  - `2` — Unstable communication
  - `3` — Servo fault

#### 2.8 `get_fresh_mode()`

- **Function:** Read the motion mode.
- **Returns:**
  - `0` — Interpolation mode
  - `1` — Refresh mode

#### 2.9 `set_fresh_mode(mode)`

- **Function:** Set the command execution mode.
- **Parameters:**
  - `mode(int)`: `0` executes commands in queue order; `1` prioritizes the latest command.
- **Returns:** `1` — Completed

#### 2.10 `get_robot_status()`

- **Function:** Read the robot's self-test status.
- **Returns:**
  - `list` Self-test results in joint order. Each entry is `0` (no fault) or a list of fault codes.

| Fault code | Meaning |
| ---: | --- |
| 0 | Communication fault |
| 1 | Incorrect servo model |
| 2 | Servo firmware version too low |
| 3 | Invalid P parameter |
| 4 | Invalid D parameter |
| 5 | Invalid I parameter |
| 6 | Invalid clockwise deadband parameter |
| 7 | Invalid counterclockwise deadband parameter |
| 8 | Phase fault |
| 9 | Invalid return delay |
| 10 | Invalid minimum starting force |
| 11 | Servo fault |

#### 2.11 `focus_all_servos()`

- **Function:** Power on all servos.
- **Returns:** `1` — Completed

#### 2.12 `set_vision_mode(flag)`

- **Function:** Set vision tracking mode. When enabled, it limits orientation flips during `send_coords` in refresh mode.
- **Parameters:**
  - `flag(int)`: `0` disables it; `1` enables it.
- **Returns:** `1` — Completed

### 3. MDI operation and control

#### 3.1 `get_angles()`

- **Function:** Read the current angle of each joint.
- **Returns:** `list` Angles of the six joints, in degrees.

#### 3.2 `send_angle(id, degree, speed)`

- **Function:** Send a target angle to one joint.
- **Parameters:**
  - `id(int)`: Joint ID from 1 to 6.
  - `degree(int | float)`: Target angle; see the table below for limits.
  - `speed(int)`: Motion speed from 1 to 100.

  | Joint | Range |
  | --- | --- |
  | J1, J5 | -168 to 168° |
  | J2 | -135 to 135° |
  | J3, J4 | -145 to 145° |
  | J6 | -180 to 180° |
- **Returns:** `1` — Completed

#### 3.3 `send_angles(angles, speed)`

- **Function:** Send target angles for all six joints.
- **Parameters:**
  - `angles(list)`: Target angles for the six joints, in degrees.
  - `speed(int)`: Motion speed from 1 to 100.
- **Returns:** `1` — Completed

#### 3.4 `get_radians()`

- **Function:** Read the current angles of all six joints in radians.
- **Returns:** `list` Angles in radians for joints 1 through 6, rounded to three decimal places.

#### 3.5 `send_radians(radians, speed)`

- **Function:** Send target angles in radians for all six joints.
- **Parameters:**
  - `radians(list)`: Target angles in radians for joints 1 through 6, in order.
  - `speed(int)`: Motion speed from 1 to 100.
- **Returns:** `1` — Completed

#### 3.6 `go_home()`

- **Function:** Move all six joints to 0° at speed 10.
- **Returns:** `1` — Completed

#### 3.7 `get_coords(angles=None)`

- **Function:** Read the arm's coordinates in the base frame.
- **Parameters:**
  - `angles(list | None)` (optional): Six joint angles. Omit to read the current coordinates.
- **Returns:** `list` Coordinates [x, y, z, rx, ry, rz]: the first three in millimeters and the last three in degrees.

#### 3.8 `send_coord(id, coord, speed)`

- **Function:** Send a target value for one coordinate axis.
- **Parameters:**
  - `id(int)`: Coordinate ID: 1 through 6 correspond to x, y, z, rx, ry, and rz, respectively.
  - `coord(int | float)`: Target coordinate; see the table below for limits.
  - `speed(int)`: Motion speed from 1 to 100.

  | Axis | Range |
  | --- | --- |
  | x, y | -350 to 350 mm |
  | z | -41 to 523.9 mm |
  | rx, ry, rz | -180 to 180° |
- **Returns:** `1` — Completed

#### 3.9 `send_coords(coords, speed, mode=None)`

- **Function:** Send a target position and orientation.
- **Parameters:**
  - `coords(list)`: Coordinates [x, y, z, rx, ry, rz]: the first three in millimeters and the last three in degrees.
  - `speed(int)`: Motion speed from 1 to 100.
  - `mode(int | None)`: `0` selects nonlinear motion; `1` selects linear motion. Defaults to `None`.
- **Returns:** `1` — Completed

#### 3.10 `get_angles_plan()`

- **Function:** Read the planned joint angles.
- **Returns:** `list` Planned angles of the six joints, in degrees.

#### 3.11 `get_coords_plan()`

- **Function:** Read the planned coordinates in the base frame.
- **Returns:** `list` Coordinates [x, y, z, rx, ry, rz]: the first three in millimeters and the last three in degrees.

#### 3.12 `wait(t)`

- **Function:** Wait for the specified duration.
- **Parameters:**
  - `t(int | float)`: Time to wait, in seconds; must be greater than or equal to 0.
- **Returns:** The current robot arm instance

#### 3.13 `pause()`

- **Function:** Pause arm motion.
- **Returns:**
  - `1` — Stopped
  - `0` — Not stopped
  - `-1` — Error

#### 3.14 `sync_send_angles(degrees, speed, timeout=15)`

- **Function:** Send target joint angles and wait until the arm reaches them or the timeout expires.
- **Parameters:**
  - `degrees(list)`: Target angles for the six joints, in degrees.
  - `speed(int)`: Motion speed from 1 to 100.
  - `timeout(int | float)`: Time to wait, in seconds. Defaults to 15.
- **Returns:** `1` — Wait ended

#### 3.15 `sync_send_coords(coords, speed, mode=0, timeout=15)`

- **Function:** Send a target position and orientation and wait until the arm reaches them or the timeout expires.
- **Parameters:**
  - `coords(list)`: Coordinates [x, y, z, rx, ry, rz]: the first three in millimeters and the last three in degrees.
  - `speed(int)`: Motion speed from 1 to 100.
  - `mode(int)`: Motion mode: `0` for nonlinear motion, `1` for linear motion.
  - `timeout(int | float)`: Time to wait, in seconds. Defaults to 15.
- **Returns:** `1` — Wait ended

#### 3.16 `get_angles_coords()`

- **Function:** Read the current joint angles and coordinates.
- **Returns:** `list` 12 values: the six joint angles (degrees), followed by `x, y, z` (millimeters) and `rx, ry, rz` (degrees).

#### 3.17 `is_paused()`

- **Function:** Check whether the arm is paused.
- **Returns:**
  - `1` — Paused
  - `0` — Not paused
  - `-1` — Error

#### 3.18 `resume()`

- **Function:** Resume arm motion.
- **Returns:** `1` — Completed

#### 3.19 `stop()`

- **Function:** Stop arm motion.
- **Returns:**
  - `1` — Stopped
  - `0` — Not stopped
  - `-1` — Error

#### 3.20 `is_in_position(data, id=0)`

- **Function:** Check whether the arm has reached its target.
- **Parameters:**
  - `data(list)`: Six joint angles or six coordinate values.
  - `id(int)`: `0` for joint angles (default), `1` for coordinates.
- **Returns:**
  - `1` — At target
  - `0` — Not at target
  - `-1` — Error

#### 3.21 `is_moving()`

- **Function:** Check whether the arm is moving.
- **Returns:**
  - `1` — Moving
  - `0` — Stationary
  - `-1` — Error

#### 3.22 `angles_to_coords(angles)`

- **Function:** Convert joint angles to coordinates.
- **Parameters:**
  - `angles(list)`: Angles of the six joints, in degrees.
- **Returns:** `list` Coordinates [x, y, z, rx, ry, rz]: the first three in millimeters and the last three in degrees.

#### 3.23 `solve_inv_kinematics(target_coords, current_angles)`

- **Function:** Calculate the joint angles for a target pose.
- **Parameters:**
  - `target_coords(list)`: Coordinates [x, y, z, rx, ry, rz]: the first three in millimeters and the last three in degrees.
  - `current_angles(list)`: Current angles of the six joints, in degrees.
- **Returns:**
  - `list` The six calculated joint angles.
  - `str` Returns `No solution for conversion` if no solution exists.
  - `-1` — Read failed

### 4. Jog and encoder control

#### 4.1 `jog_angle(joint_id, direction, speed)`

- **Function:** Jog one joint.
- **Parameters:**
  - `joint_id(int)`: Joint ID from 1 to 6.
  - `direction(int)`: `0` for the negative direction, `1` for the positive direction.
  - `speed(int)`: Motion speed from 1 to 100.
- **Returns:** `1` — Completed

#### 4.2 `jog_coord(coord_id, direction, speed)`

- **Function:** Jog along one coordinate axis.
- **Parameters:**
  - `coord_id(int)`: Coordinate ID from 1 to 6.
  - `direction(int)`: `0` for the negative direction, `1` for the positive direction.
  - `speed(int)`: Motion speed from 1 to 100.
- **Returns:** `1` — Completed

#### 4.3 `jog_rpy(end_direction, direction, speed)`

- **Function:** Rotate the end effector about a fixed axis of the base frame.
- **Parameters:**
  - `end_direction(int)`: `1` through `3` select roll, pitch, and yaw, respectively.
  - `direction(int)`: `0` for reverse rotation, `1` for forward rotation.
  - `speed(int)`: Motion speed from 1 to 100.
- **Returns:** `1` — Completed

#### 4.4 `jog_increment_angle(joint_id, increment, speed)`

- **Function:** Move one joint by an angular increment.
- **Parameters:**
  - `joint_id(int)`: Joint ID from 1 to 6.
  - `increment(int | float)`: Angular increment, in degrees.
  - `speed(int)`: Motion speed from 1 to 100.
- **Returns:** `1` — Completed

#### 4.5 `jog_increment_coord(id, increment, speed)`

- **Function:** Move along one axis by a coordinate increment.
- **Parameters:**
  - `id(int)`: Coordinate ID from 1 to 6.
  - `increment(int | float)`: Coordinate increment.
  - `speed(int)`: Motion speed from 1 to 100.
- **Returns:** `1` — Completed

#### 4.6 `set_encoder(joint_id, encoder, speed)`

- **Function:** Set the target encoder value for one joint.
- **Parameters:**
  - `joint_id(int)`: Joint ID from 1 to 6.
  - `encoder(int)`: Joint encoder value from 0 to 4096.
  - `speed(int)`: Motion speed from 1 to 100.

#### 4.7 `get_encoder(joint_id)`

- **Function:** Read the encoder value of one joint.
- **Parameters:**
  - `joint_id(int)`: Joint ID from 1 to 6.
- **Returns:** `int` Joint encoder value.

#### 4.8 `set_encoders(encoders, sp)`

- **Function:** Set target encoder values for all six joints.
- **Parameters:**
  - `encoders(list)`: Encoder values for the six joints, each from 0 to 4096.
  - `sp(int)`: Motion speed from 1 to 100.

#### 4.9 `get_encoders()`

- **Function:** Read the encoder values of all six joints.
- **Returns:** `list` Encoder values of the six joints.

### 5. Operating status and settings

#### 5.1 `get_joint_min_angle(joint_id)`

- **Function:** Read the lower angular limit of one joint.
- **Parameters:**
  - `joint_id(int)`: Joint ID from 1 to 6.
- **Returns:** `float` Minimum angle, in degrees.

#### 5.2 `get_joint_max_angle(joint_id)`

- **Function:** Read the upper angular limit of one joint.
- **Parameters:**
  - `joint_id(int)`: Joint ID from 1 to 6.
- **Returns:** `float` Maximum angle, in degrees.

#### 5.3 `set_joint_min(id, angle)`

- **Function:** Set the lower angular limit of one joint.
- **Parameters:**
  - `id(int)`: Joint ID from 1 to 6.
  - `angle(int)`: Minimum angle, in degrees, within the joint's motion range.
- **Returns:** `1` — Completed

#### 5.4 `set_joint_max(id, angle)`

- **Function:** Set the upper angular limit of one joint.
- **Parameters:**
  - `id(int)`: Joint ID from 1 to 6.
  - `angle(int)`: Maximum angle, in degrees, within the joint's motion range.
- **Returns:** `1` — Completed

### 6. Joint servo control

#### 6.1 `is_servo_enable(servo_id)`

- **Function:** Check the connection status of one servo.
- **Parameters:**
  - `servo_id(int)`: Servo ID from 1 to 6.
- **Returns:**
  - `1` — Connected
  - `0` — Not connected
  - `-1` — Error

#### 6.2 `is_all_servo_enable()`

- **Function:** Check the connection status of all servos.
- **Returns:**
  - `1` — All connected
  - `0` — Not all connected
  - `-1` — Error

#### 6.3 `set_servo_calibration(servo_id)`

- **Function:** Calibrate the current position of one joint as zero degrees, corresponding to encoder value 2048.
- **Parameters:**
  - `servo_id(int)`: Servo ID from 1 to 6.
- **Returns:** `1` — Completed

#### 6.4 `release_servo(servo_id, mode=None)`

- **Function:** Release one servo.
- **Parameters:**
  - `servo_id(int)`: Servo ID from 1 to 6.
  - `mode(int | None)`: Joint release mode. Damping is enabled by default; `1` disables it.
- **Returns:**
  - `1` — Released
  - `0` — Release failed
  - `-1` — Error

#### 6.5 `focus_servo(servo_id)`

- **Function:** Power on one servo.
- **Parameters:**
  - `servo_id(int)`: Servo ID from 1 to 6.
- **Returns:**
  - `1` — Powered on
  - `0` — Power-on failed
  - `-1` — Error

#### 6.6 `set_servo_data(servo_id, data_id, value, mode=None)`

- **Function:** Write a value to a servo data address.
- **Parameters:**
  - `servo_id(int)`: Servo ID from 1 to 7.
  - `data_id(int)`: Servo data address.
  - `value(int)`: Parameter value from 0 to 4096.
  - `mode(int | None)`: `None` (default) or `0` for one byte; `1` for two bytes.
- **Returns:** `1` — Completed

#### 6.7 `get_servo_data(servo_id, data_id, mode=None)`

- **Function:** Read a value from a servo data address.
- **Parameters:**
  - `servo_id(int)`: Servo ID from 1 to 7.
  - `data_id(int)`: Servo data address.
  - `mode(int | None)`: `None` (default) or `0` for one byte; `1` for two bytes.
- **Returns:**
  - `int` Parameter value from 0 to 4096 on a successful read.
  - `-1` — Read failed

#### 6.8 `joint_brake(joint_id)`

- **Function:** Brake one moving joint. Braking distance increases with speed.
- **Parameters:**
  - `joint_id(int)`: Joint ID from 1 to 6.
- **Returns:** `1` — Completed

### 7. Servo status

#### 7.1 `get_servo_speeds()`

- **Function:** Read the speed of each joint.
- **Returns:** `list` Speed of each joint.

#### 7.2 `get_servo_currents()`

- **Function:** Read the current drawn by each joint.
- **Returns:** `list` Current for each joint, from 0 to 3250 mA.

#### 7.3 `get_servo_voltages()`

- **Function:** Read the voltage of each joint.
- **Returns:** `list` Voltage for each joint, below 24 V.

#### 7.4 `get_servo_status()`

- **Function:** Read the servo fault status of each joint.
- **Returns:**
  - `list` Status in joint order. Each entry is `0` (no fault) or a list of fault codes.

| Fault code | Meaning |
| --- | --- |
| 0 | Undervoltage or overvoltage |
| 1 | Magnetic encoder fault |
| 2 | Overtemperature |
| 3 | Overcurrent |
| 5 | Overload |

#### 7.5 `get_servo_temps()`

- **Function:** Read the temperature of each joint.
- **Returns:** `list` Temperature of each joint, in degrees Celsius.

#### 7.6 `set_void_compensate(mode)`

- **Function:** Set joint backlash compensation at the end of a move.
- **Parameters:**
  - `mode(int)`: `0` disables compensation; `1` enables it.

### 8. End-effector I/O

#### 8.1 `set_color(r=0, g=0, b=0)`

- **Function:** Set the color of the end-effector light.
- **Parameters:**
  - `r(int)`: Red component from 0 to 255.
  - `g(int)`: Green component from 0 to 255.
  - `b(int)`: Blue component from 0 to 255.
- **Returns:** `1` — Completed

#### 8.2 `set_digital_output(pin_no, pin_signal)`

- **Function:** Set the level of an Atom output pin.
- **Parameters:**
  - `pin_no(int)`: Output pin: `23` or `33`.
  - `pin_signal(int)`: `0` for low, `1` for high.
- **Returns:** `1` — Completed

#### 8.3 `get_digital_input(pin_no)`

- **Function:** Read the level of an Atom input pin.
- **Parameters:**
  - `pin_no(int)`: Input pin: `19` or `22`.
- **Returns:**
  - `0` — Low
  - `1` — High

### 9. End-effector gripper control

#### 9.1 `set_gripper_state(flag, speed, _type_1=None)`

- **Function:** Open or close the gripper at the specified speed.
- **Parameters:**
  - `flag(int)`: `0` to open, `1` to close.
  - `speed(int)`: Gripper speed from 1 to 100.
  - `_type_1(int | None)`: `1` for an adaptive gripper, `2` for a five-finger dexterous hand, `3` for a parallel gripper, and `4` for a flexible gripper.
- **Returns:** `1` — Completed

#### 9.2 `set_gripper_value(gripper_value, speed, gripper_type=None)`

- **Function:** Move the gripper to a target position at the specified speed.
- **Parameters:**
  - `gripper_value(int)`: Target position from 0 to 100.
  - `speed(int)`: Gripper speed from 1 to 100.
  - `gripper_type(int | None)`: `1` for an adaptive gripper, `3` for a parallel gripper, and `4` for a flexible gripper.
- **Returns:** `1` — Completed

#### 9.3 `set_gripper_calibration()`

- **Function:** Set the current gripper position as zero.
- **Returns:** `1` — Completed

#### 9.4 `init_electric_gripper()`

- **Function:** Initialize the electric gripper. Run once after connecting or removing the gripper.
- **Returns:** `1` — Completed

#### 9.5 `set_electric_gripper(status)`

- **Function:** Open or close the electric gripper.
- **Parameters:**
  - `status(int)`: `0` to open, `1` to close.
- **Returns:** `1` — Completed

#### 9.6 `set_gripper_mode(mode)`

- **Function:** Set the gripper communication mode.
- **Parameters:**
  - `mode(int)`: `0` for transparent transmission, `1` for port mode.
- **Returns:** `1` — Completed

#### 9.7 `get_gripper_mode()`

- **Function:** Read the gripper communication mode.
- **Returns:**
  - `0` — Transparent transmission
  - `1` — Port mode

### 10. Base I/O

#### 10.1 `set_basic_output(pin_no, pin_signal)`

- **Function:** Set the level of a base output pin.
- **Parameters:**
  - `pin_no(int)`: Base pin number from 1 to 6.
  - `pin_signal(int)`: `0` for low, `1` for high.
- **Returns:** `1` — Completed

#### 10.2 `get_basic_input(pin_no)`

- **Function:** Read the level of a base input pin.
- **Parameters:**
  - `pin_no(int)`: Base pin number from 1 to 6.
- **Returns:**
  - `0` — Low
  - `1` — High

### 11. WLAN settings

#### 11.1 `set_ssid_pwd(account, password)`

- **Function:** Set the Wi-Fi network name and password for the M5.
- **Parameters:**
  - `account(str)`: Wi-Fi network name.
  - `password(str)`: Wi-Fi password.
- **Returns:** `1` — Completed

#### 11.2 `get_ssid_pwd()`

- **Function:** Read the M5 Wi-Fi network name and password.
- **Returns:** `tuple` Wi-Fi network name and password as `(account, password)`.

#### 11.3 `set_server_port(port)`

- **Function:** Set the port used by the controller's server.
- **Parameters:**
  - `port(int)`: New port number.
- **Returns:** `1` — Completed

### 12. TOF

#### 12.1 `get_tof_distance()`

- **Function:** Read the distance measured by an external time-of-flight sensor.
- **Returns:** `int` Measured distance, in millimeters.

### 13. Coordinate transformations

#### 13.1 `set_tool_reference(coords)`

- **Function:** Set the tool coordinate frame.
- **Parameters:**
  - `coords(list)`: Coordinates [x, y, z, rx, ry, rz]: the first three in millimeters and the last three in degrees.
- **Returns:** `1` — Completed

#### 13.2 `get_tool_reference()`

- **Function:** Read the tool coordinate frame.
- **Returns:** `list` Coordinates [x, y, z, rx, ry, rz]: the first three in millimeters and the last three in degrees.

#### 13.3 `set_world_reference(coords)`

- **Function:** Set the world coordinate frame.
- **Parameters:**
  - `coords(list)`: Coordinates [x, y, z, rx, ry, rz]: the first three in millimeters and the last three in degrees.
- **Returns:** `1` — Completed

#### 13.4 `get_world_reference()`

- **Function:** Read the world coordinate frame.
- **Returns:** `list` Coordinates [x, y, z, rx, ry, rz]: the first three in millimeters and the last three in degrees.

#### 13.5 `set_reference_frame(rftype)`

- **Function:** Set the reference frame.
- **Parameters:**
  - `rftype(int)`: `0` for the base frame, `1` for the tool frame.
- **Returns:** `1` — Completed

#### 13.6 `get_reference_frame()`

- **Function:** Read the reference frame.
- **Returns:**
  - `0` — Base frame
  - `1` — Tool frame

#### 13.7 `set_movement_type(move_type)`

- **Function:** Set the motion mode.
- **Parameters:**
  - `move_type(int)`: `0` for joint motion, `1` for linear motion.
- **Returns:** `1` — Completed

#### 13.8 `get_movement_type()`

- **Function:** Read the motion mode.
- **Returns:**
  - `0` — Joint motion
  - `1` — Linear motion

#### 13.9 `set_end_type(end)`

- **Function:** Set the end-effector frame.
- **Parameters:**
  - `end(int)`: `0` for the flange, `1` for the tool.
- **Returns:** `1` — Completed

#### 13.10 `get_end_type()`

- **Function:** Read the end-effector frame.
- **Returns:**
  - `0` — Flange
  - `1` — Tool

### 14. Local GPIO

These functions control GPIO on the host running Python. The host must support `RPi.GPIO`.

#### 14.1 `gpio_init()`

- **Function:** Initialize local GPIO using BCM pin numbering.
- **Returns:** `None` — No return value

#### 14.2 `gpio_output(pin, v)`

- **Function:** Set the level of a local GPIO output pin.
- **Parameters:**
  - `pin(int)`: GPIO pin number.
  - `v(int)`: `0` for low, `1` for high.
- **Returns:** `None` — No return value

### 15. `utils` module

To use these helper functions, import the module at the start of your file:

```python
from pymycobot import utils
```

#### 15.1 `utils.get_port_list()`

- **Function:** List the currently available serial ports.
- **Returns:** `list` Serial port names.

#### 15.2 `utils.detect_port_of_basic()`

- **Function:** Find the first detected M5 Basic serial port.
- **Returns:**
  - `str` The detected serial port name.
  - `None` — No port detected

### 16. Pro force-controlled gripper

#### 16.1 `set_pro_gripper(address, value, gripper_id=14)`

- **Function:** Set a Pro force-controlled gripper parameter by command address.
- **Parameters:**
  - `address(int)`: Command address.
  - `value(int)`: Value for the selected command.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.

  | Function | gripper_id | address | value |
  | ---- | ---- |---- |----- |
  | Set gripper ID | 14 | 3 | 1 to 254 |
  | Set gripper enable state | 14 | 10 | 0 (disable) or 1 (enable) |
  | Set clockwise error tolerance | 14 | 21 | 0 to 16 |
  | Set counterclockwise error tolerance | 14 | 23 | 0 to 16 |
  | Set minimum starting force | 14 | 25 | 0 to 254 |
  | Set I/O output | 14 | 29 | 0, 1, 16, 17 |
  | Set I/O opening angle | 14 | 30 | 0 to 100 |
  | Set I/O closing angle | 14 | 31 | 0 to 100 |
  | Set servo backlash compensation value | 14 | 41 | 0 to 100 |
  | Set gripping current | 14 | 43 | 1 to 254 |
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 16.2 `get_pro_gripper(address, gripper_id=14)`

- **Function:** Read a Pro force-controlled gripper parameter by command address.
- **Parameters:**
  - `address(int)`: Command address.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.

  | Function | gripper_id | address |
  | ---- | ---- |---- |
  | Read major firmware version | 14 | 1 |
  | Read minor firmware version | 14 | 2 |
  | Read gripper ID | 14 | 4 |
  | Read clockwise error tolerance | 14 | 22 |
  | Read counterclockwise error tolerance | 14 | 24 |
  | Read minimum starting force | 14 | 26 |
  | Read I/O opening angle | 14 | 34 |
  | Read I/O closing angle | 14 | 35 |
  | Read number of queued items | 14 | 40 |
  | Read servo backlash compensation value | 14 | 42 |
  | Read gripping current | 14 | 44 |
- **Returns:**
  - `-1` — No data read

  | Function | Return value |
  | ---- | ---- |
  | Read major firmware version | Major version |
  | Read minor firmware version | Minor version |
  | Read gripper ID | 1 to 254 |
  | Read clockwise error tolerance | 0 to 254 |
  | Read counterclockwise error tolerance | 0 to 254 |
  | Read minimum starting force | 0 to 254 |
  | Read I/O opening angle | 0 to 100 |
  | Read I/O closing angle | 0 to 100 |
  | Read number of queued items | Number of items in the current absolute-control queue |
  | Read servo backlash compensation value | 0 to 100 |
  | Read gripping current | 1 to 254 |

#### 16.3 `set_pro_gripper_angle(gripper_angle, gripper_id=14)`

- **Function:** Set the force-controlled gripper angle.
- **Parameters:**
  - `gripper_angle(int)`: Gripper angle from 0 to 100.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 16.4 `get_pro_gripper_angle(gripper_id=14)`

- **Function:** Read the force-controlled gripper angle.
- **Parameters:**
  - `gripper_id(int)` (optional): Gripper ID from 1 to 254. Defaults to 14.
- **Returns:** `int` Gripper angle from 0 to 100.

#### 16.5 `set_pro_gripper_open(gripper_id=14)`

- **Function:** Open the force-controlled gripper.
- **Parameters:**
  - `gripper_id(int)` (optional): Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 16.6 `set_pro_gripper_close(gripper_id=14)`

- **Function:** Close the force-controlled gripper.
- **Parameters:**
  - `gripper_id(int)` (optional): Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 16.7 `set_pro_gripper_calibration(gripper_id=14)`

- **Function:** Set the zero position of the force-controlled gripper before first use.
- **Parameters:**
  - `gripper_id(int)` (optional): Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 16.8 `get_pro_gripper_status(gripper_id=14)`

- **Function:** Read the grip status of the force-controlled gripper.
- **Parameters:**
  - `gripper_id(int)` (optional): Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Moving
  - `1` — Stopped without gripping an object
  - `2` — Stopped while gripping an object
  - `3` — Gripped object dropped

#### 16.9 `set_pro_gripper_torque(torque_value, gripper_id=14)`

- **Function:** Set the torque of the force-controlled gripper.
- **Parameters:**
  - `torque_value(int)`: Torque from 100 to 300.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 16.10 `get_pro_gripper_torque(gripper_id=14)`

- **Function:** Read the torque of the force-controlled gripper.
- **Parameters:**
  - `gripper_id(int)` (optional): Gripper ID from 1 to 254. Defaults to 14.
- **Returns:** `int` Gripper torque from 100 to 300.

#### 16.11 `set_pro_gripper_speed(speed, gripper_id=14)`

- **Function:** Set the speed of the force-controlled gripper.
- **Parameters:**
  - `speed(int)`: Gripper motion speed from 1 to 100.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 16.12 `get_pro_gripper_speed(gripper_id=14)`

- **Function:** Read the default speed of the force-controlled gripper.
- **Parameters:**
  - `gripper_id(int)` (optional): Gripper ID from 1 to 254. Defaults to 14.
- **Returns:** `int` Default gripper speed from 1 to 100.

#### 16.13 `set_pro_gripper_abs_angle(gripper_angle, gripper_id=14)`

- **Function:** Set the absolute angle of the force-controlled gripper.
- **Parameters:**
  - `gripper_angle(int)`: Gripper angle from 0 to 100.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 16.14 `set_pro_gripper_pause(gripper_id=14)`

- **Function:** Pause motion.
- **Parameters:**
  - `gripper_id(int)` (optional): Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 16.15 `set_pro_gripper_resume(gripper_id=14)`

- **Function:** Resume motion.
- **Parameters:**
  - `gripper_id(int)` (optional): Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 16.16 `set_pro_gripper_stop(gripper_id=14)`

- **Function:** Stop motion.
- **Parameters:**
  - `gripper_id(int)` (optional): Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

### 17. myGripper H100 three-finger gripper

#### 17.1 `get_hand_firmware_major_version(gripper_id=14)`

- **Function:** Read the major gripper firmware version.
- **Parameters:**
  - `gripper_id(int)` (optional): Gripper ID from 1 to 254. Defaults to 14.
- **Returns:** `float` Major gripper firmware version.

#### 17.2 `get_hand_firmware_minor_version(gripper_id=14)`

- **Function:** Read the minor gripper firmware version.
- **Parameters:**
  - `gripper_id(int)` (optional): Gripper ID from 1 to 254. Defaults to 14.
- **Returns:** `int` Minor gripper firmware version.

#### 17.3 `set_hand_gripper_id(id_value, gripper_id=14)`

- **Function:** Set the gripper ID.
- **Parameters:**
  - `id_value(int)`: New ID from 1 to 254.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 17.4 `get_hand_gripper_id(gripper_id=14)`

- **Function:** Read the gripper ID.
- **Parameters:**
  - `gripper_id(int)` (optional): Gripper ID from 1 to 254. Defaults to 14.
- **Returns:** `int` Gripper ID.

#### 17.5 `set_hand_gripper_angle(joint_id, gripper_angle, gripper_id=14)`

- **Function:** Set the angle of one gripper joint.
- **Parameters:**
  - `joint_id(int)`: Gripper joint ID from 1 to 6.
  - `gripper_angle(int)`: Gripper angle from 0 to 100.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 17.6 `get_hand_gripper_angle(joint_id, gripper_id=14)`

- **Function:** Read the angle of one gripper joint.
- **Parameters:**
  - `joint_id(int)`: Gripper joint ID from 1 to 6.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:** `int` Angle of the specified joint, from 0 to 100.

#### 17.7 `set_hand_gripper_angles(gripper_angles, speed, gripper_id=14)`

- **Function:** Set the angles of all gripper joints.
- **Parameters:**
  - `gripper_angles(list)`: Six angle values, each from 0 to 100.
  - `speed(int)`: Gripper speed from 1 to 100.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 17.8 `get_hand_gripper_angles(gripper_id=14)`

- **Function:** Read the angles of all gripper joints.
- **Parameters:**
  - `gripper_id(int)` (optional): Gripper ID from 1 to 254. Defaults to 14.
- **Returns:** `list` Six joint angles, each from 0 to 100.

#### 17.9 `set_hand_gripper_torque(joint_id, torque_value, gripper_id=14)`

- **Function:** Set the torque of one gripper joint.
- **Parameters:**
  - `joint_id(int)`: Gripper joint ID from 1 to 6.
  - `torque_value(int)`: Gripper joint torque from 100 to 300.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 17.10 `get_hand_gripper_torque(joint_id, gripper_id=14)`

- **Function:** Read the torque of one gripper joint.
- **Parameters:**
  - `joint_id(int)`: Gripper joint ID from 1 to 6.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:** `int` Torque of the specified joint, from 100 to 300.

#### 17.11 `set_hand_gripper_calibrate(joint_id, gripper_id=14)`

- **Function:** Calibrate the zero position of one gripper joint.
- **Parameters:**
  - `joint_id(int)`: Gripper joint ID from 1 to 6.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 17.12 `get_hand_gripper_status(gripper_id=14)`

- **Function:** Read the gripper's grip status.
- **Parameters:**
  - `gripper_id(int)` (optional): Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Moving
  - `1` — Stopped without gripping an object
  - `2` — Stopped while gripping an object
  - `3` — Gripped object dropped

#### 17.13 `set_hand_gripper_enabled(flag, gripper_id=14)`

- **Function:** Set the gripper enable state.
- **Parameters:**
  - `flag(int)`: Enable state: `0` or `1`.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 17.14 `set_hand_gripper_speed(joint_id, speed, gripper_id=14)`

- **Function:** Set the speed of one gripper joint.
- **Parameters:**
  - `joint_id(int)`: Gripper joint ID from 1 to 6.
  - `speed(int)`: Gripper speed from 1 to 100.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 17.15 `get_hand_gripper_default_speed(joint_id, gripper_id=14)`

- **Function:** Read the default speed of one gripper joint.
- **Parameters:**
  - `joint_id(int)`: Gripper joint ID from 1 to 6.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:** `int` Default speed of the specified joint, from 1 to 100.

#### 17.16 `set_hand_gripper_p(joint_id, value, gripper_id=14)`

- **Function:** Set the P value for one gripper joint.
- **Parameters:**
  - `joint_id(int)`: Gripper joint ID from 1 to 6.
  - `value(int)`: Parameter value from 0 to 254.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 17.17 `get_hand_gripper_p(joint_id, gripper_id=14)`

- **Function:** Read the P value for one gripper joint.
- **Parameters:**
  - `joint_id(int)`: Gripper joint ID from 1 to 6.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:** `int` P value for the specified joint, from 0 to 254.

#### 17.18 `set_hand_gripper_d(joint_id, value, gripper_id=14)`

- **Function:** Set the D value for one gripper joint.
- **Parameters:**
  - `joint_id(int)`: Gripper joint ID from 1 to 6.
  - `value(int)`: Parameter value from 0 to 254.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 17.19 `get_hand_gripper_d(joint_id, gripper_id=14)`

- **Function:** Read the D value for one gripper joint.
- **Parameters:**
  - `joint_id(int)`: Gripper joint ID from 1 to 6.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:** `int` D value for the specified joint, from 0 to 254.

#### 17.20 `set_hand_gripper_i(joint_id, value, gripper_id=14)`

- **Function:** Set the I value for one gripper joint.
- **Parameters:**
  - `joint_id(int)`: Gripper joint ID from 1 to 6.
  - `value(int)`: Parameter value from 0 to 254.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 17.21 `get_hand_gripper_i(joint_id, gripper_id=14)`

- **Function:** Read the I value for one gripper joint.
- **Parameters:**
  - `joint_id(int)`: Gripper joint ID from 1 to 6.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:** `int` I value for the specified joint, from 0 to 254.

#### 17.22 `set_hand_gripper_min_pressure(joint_id, value, gripper_id=14)`

- **Function:** Set the minimum starting force for one gripper joint.
- **Parameters:**
  - `joint_id(int)`: Gripper joint ID from 1 to 6.
  - `value(int)`: Parameter value from 0 to 254.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 17.23 `get_hand_gripper_min_pressure(joint_id, gripper_id=14)`

- **Function:** Read the minimum starting force for one gripper joint.
- **Parameters:**
  - `joint_id(int)`: Gripper joint ID from 1 to 6.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:** `int` Minimum starting force for the specified joint, from 0 to 254.

#### 17.24 `set_hand_gripper_clockwise(joint_id, value, gripper_id=14)`

- **Function:** Set the clockwise error tolerance for one gripper joint.
- **Parameters:**
  - `joint_id(int)`: Gripper joint ID from 1 to 6.
  - `value(int)`: Parameter value from 0 to 16.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 17.25 `get_hand_gripper_clockwise(joint_id, gripper_id=14)`

- **Function:** Read the clockwise error tolerance for one gripper joint.
- **Parameters:**
  - `joint_id(int)`: Gripper joint ID from 1 to 6.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:** `int` Clockwise error tolerance for the specified joint, from 0 to 16.

#### 17.26 `set_hand_gripper_counterclockwise(joint_id, value, gripper_id=14)`

- **Function:** Set the counterclockwise error tolerance for one gripper joint.
- **Parameters:**
  - `joint_id(int)`: Gripper joint ID from 1 to 6.
  - `value(int)`: Parameter value from 0 to 16.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 17.27 `get_hand_gripper_counterclockwise(joint_id, gripper_id=14)`

- **Function:** Read the counterclockwise error tolerance for one gripper joint.
- **Parameters:**
  - `joint_id(int)`: Gripper joint ID from 1 to 6.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.
- **Returns:** `int` Counterclockwise error tolerance for the specified joint, from 0 to 16.

#### 17.28 `set_hand_gripper_pinch_action(pinch_pose, rank_mode, idle_flag=False, gripper_id=14)`

- **Function:** Set the coordinated gripper action and speed.
- **Parameters:**
  - `pinch_pose(int)`: Gripping action; see the table below.
  - `rank_mode(int)`: Closing level, normally 0 to 5. For a three-finger grip, use 1 to 20.
  - `idle_flag(bool)`: Idle-finger control. Defaults to `False`. Set to `True` to control the idle fingers freely.
  - `gripper_id(int)`: Gripper ID from 1 to 254. Defaults to 14.

| pinch_pose | Gripping action |
| --- | --- |
| 0 | Return all joints to zero |
| 1 | Pinch with the index finger and thumb |
| 2 | Pinch with the middle finger and thumb |
| 3 | Pinch with the index and middle fingers |
| 4 | Three-finger pinch |

- **Returns:**
  - `0` — Failure
  - `1` — Success

#### 17.29 `get_hand_gripper_type(gripper_id=14)`

- **Function:** Read the device type (left or right hand).
- **Parameters:**
  - `gripper_id(int)` (optional): Gripper ID from 1 to 254. Defaults to 14.
- **Returns:**
  - `0` — Left hand
  - `1` — Right hand

## MyCobot 320 Socket

Start the corresponding server before using `MyCobot320Socket` to control the arm over TCP/IP.

### 1. Client

```python
# demo
from pymycobot import MyCobot320Socket
# Port 9000 is used by default
mc = MyCobot320Socket("192.168.10.10",9000)

res = mc.get_angles()
print(res)

mc.send_angles([0,0,0,0,0,0],20)
...
```

### 2. Server

For connection instructions, see [TCP/IP](3_TCPIP.md).
