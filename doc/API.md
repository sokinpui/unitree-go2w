## Unitree SDK2Py API Documentation

This document provides a detailed reference for the `unitree_sdk2py` package, a Python SDK for interacting with Unitree robots like the Go2, B2, G1, and H1.

### 1. Core Concepts

The SDK operates on a service-based architecture over DDS (Data Distribution Service). You interact with the robot by using a **Client** to make requests to a specific **Service** running on the robot.

**Key Steps for Usage:**

1.  **Initialize the Channel Factory:** This must be done once per application. It sets up the underlying DDS communication system.

    ```python
    from unitree_sdk2py.core.channel import ChannelFactoryInitialize

    # Initialize with domain ID 0 and your robot's network interface
    ChannelFactoryInitialize(0, "enp3s0")
    ```

2.  **Instantiate a Client:** Choose the client corresponding to the robot and service you want to use.
    ```python
    from unitree_sdk2py.go2.sport.sport_client import SportClient
    sport_client = SportClient()
    ```
3.  **Initialize the Client:** This step registers the client's API methods.
    ```python
    sport_client.Init()
    ```
4.  **Call API Methods:** You can now call the methods defined in the client to control the robot.
    ```python
    # Make the robot stand up
    code = sport_client.StandUp()
    if code == 0:
        print("StandUp command successful.")
    else:
        print(f"StandUp command failed with code: {code}")
    ```

### 2. Core Communication (`unitree_sdk2py.core`)

This module handles the low-level DDS communication. While you typically won't use it directly, it's good to understand its components.

- `ChannelFactoryInitialize(id, networkInterface)`: Initializes the global DDS communication environment. Must be called before any other SDK function.
  - `id` (int): The DDS domain ID. Usually `0`.
  - `networkInterface` (str): The name of the network interface connected to the robot (e.g., `"enp3s0"` or `"eth0"`).
- `ChannelPublisher`: A class for publishing messages to a DDS topic. Used for sending low-level commands.
- `ChannelSubscriber`: A class for subscribing to messages from a DDS topic. Used for receiving low-level state data.

### 3. RPC Framework (`unitree_sdk2py.rpc`)

This module provides the foundation for the Request-Response communication pattern.

#### `Client` (Base Class)

All service-specific clients inherit from this class.

- `Init()`: Initializes the client and registers its available API calls.
- `SetTimeout(timeout)`: Sets the timeout in seconds for waiting for a response from the server.
- `GetApiVersion()`: Returns the API version string of the client-side implementation.
- `GetServerApiVersion()`: Communicates with the robot to get the API version of the running service. Returns a tuple `(code, version_string)`. It's good practice to compare this with the client version to ensure compatibility.
- `WaitLeaseApplied()`: If the client was initialized with `enableLease=True`, this method blocks until the client has successfully acquired a control lease.
- `GetLeaseId()`: Returns the current control lease ID.

### 4. Robot-Specific APIs

#### 4.1. Unitree Go2

##### **`unitree_sdk2py.go2.sport.SportClient`**

Provides high-level motion control for the Go2 robot.

- **Basic Movements & States**
  - `Damp()`: Puts the robot in a damped state (zero torque on all motors).
  - `StandUp()`: Commands the robot to stand up from a lying or sitting position.
  - `StandDown()`: Commands the robot to lie down.
  - `RecoveryStand()`: An alternative standing-up command.
  - `BalanceStand()`: Commands the robot to enter a balancing stance.
  - `Sit()`: Commands the robot to sit down.
  - `RiseSit()`: Commands the robot to stand up from a sitting position.
  - `StopMove()`: Halts any ongoing movement.
  - `Move(vx, vy, vyaw)`: Moves the robot with a specified velocity. This is a non-blocking call.
    - `vx` (float): Forward velocity (m/s).
    - `vy` (float): Sideways velocity (m/s).
    - `vyaw` (float): Rotational velocity (rad/s).
  - `Euler(roll, pitch, yaw)`: Adjusts the robot's body orientation.
  - `SpeedLevel(level)`: Sets the robot's movement speed level.
  - `Pose(flag)`: Commands the robot to strike a pose.
- **Pre-programmed Actions**
  - `Hello()`: Performs a "hello" action.
  - `Stretch()`: Performs a stretching action.
  - `Content()`: Performs a content/happy action.
  - `Heart()`: Makes a heart shape.
  - `Dance1()`: Performs the first pre-programmed dance.
  - `Dance2()`: Performs the second pre-programmed dance.
  - `Scrape()`: Performs a scraping action with its foot.
  - `FrontFlip()`, `FrontJump()`, `FrontPounce()`, `LeftFlip()`, `BackFlip()`: Various acrobatic maneuvers.
  - `HandStand(flag)`: Commands the robot to do a handstand.
- **Gait Control**
  - `FreeWalk()`: Enables free walking mode.
  - `ClassicWalk(flag)`: Toggles the classic walking gait.
  - `StaticWalk()`: Enters a static walking gait.
  - `TrotRun()`: Enters a trotting/running gait.
  - `WalkUpright(flag)`: Toggles walking in an upright posture.
- **System & Configuration**
  - `SwitchJoystick(on)`: Enables or disables joystick control.
  - `AutoRecoverySet(enabled)`: Enables or disables the automatic recovery feature (standing up after a fall).
  - `AutoRecoveryGet()`: Gets the current status of the auto-recovery feature. Returns `(code, enabled_status)`.

##### **`unitree_sdk2py.go2.robot_state.RobotStateClient`**

Manages robot services.

- `ServiceList()`: Retrieves a list of all available services on the robot. Returns `(code, service_list)`, where `service_list` is a list of `ServiceState` objects. Each object has `name`, `status`, and `protect` attributes.
- `ServiceSwitch(name, switch)`: Enables or disables a specific service.
  - `name` (str): The name of the service (e.g., `"sport"`).
  - `switch` (bool): `True` to enable, `False` to disable.
- `SetReportFreq(interval, duration)`: Configures the frequency of state reporting.

##### **`unitree_sdk2py.go2.video.VideoClient`**

Fetches video from the robot's main cameras.

- `GetImageSample()`: Captures a single image frame. Returns `(code, image_data)`, where `image_data` is a byte array of the JPG image.

##### **`unitree_sdk2py.go2.vui.VuiClient`**

Controls Voice/User Interface elements like lights and speakers.

- `SetSwitch(enable)`: Toggles the VUI system on or off.
- `GetSwitch()`: Gets the current on/off status of the VUI system.
- `SetVolume(level)`: Sets the speaker volume.
- `GetVolume()`: Gets the current speaker volume.
- `SetBrightness(level)`: Sets the brightness of the headlamps.
- `GetBrightness()`: Gets the current brightness of the headlamps.

##### **`unitree_sdk2py.go2.obstacles_avoid.ObstaclesAvoidClient`**

Manages the obstacle avoidance feature.

- `SwitchSet(on)`: Enables or disables the obstacle avoidance system.
- `SwitchGet()`: Gets the current status of the obstacle avoidance system.
- `Move(vx, vy, vyaw)`: Moves the robot with obstacle avoidance enabled.
- `UseRemoteCommandFromApi(isRemoteCommandsFromApi)`: A configuration setting for the service.

---

#### 4.2. Unitree B2

The B2 clients are very similar to the Go2 clients.

- **`unitree_sdk2py.b2.sport.SportClient`**: Contains motion commands like `Damp`, `BalanceStand`, `StandUp`, `Move`, `TrajectoryFollow`, etc.
- **`unitree_sdk2py.b2.robot_state.RobotStateClient`**: Identical to the Go2 `RobotStateClient`.
- **`unitree_sdk2py.b2.front_video.FrontVideoClient`**: Gets an image from the front camera (`GetImageSample()`).
- **`unitree_sdk2py.b2.back_video.BackVideoClient`**: Gets an image from the back camera (`GetImageSample()`).
- **`unitree_sdk2py.b2.vui.VuiClient`**: Identical to the Go2 `VuiClient`.

---

#### 4.3. Unitree G1

##### **`unitree_sdk2py.g1.loco.LocoClient`**

Provides locomotion control for the G1 humanoid robot.

- `SetFsmId(fsm_id)`: Sets the Finite State Machine ID for direct mode control.
- `SetVelocity(vx, vy, omega, duration)`: Sets the robot's walking velocity.
- `SetStandHeight(stand_height)`: Adjusts the robot's standing height.
- `Damp()`: Puts the robot in a zero-torque state.
- `Start()`: Initiates the walking state.
- `Move(vx, vy, vyaw, continuous_move)`: A convenient wrapper for `SetVelocity`.
- `WaveHand(turn_flag)`: Commands the robot to wave its hand.
- `ShakeHand(stage)`: Initiates a multi-stage handshake action.

##### **`unitree_sdk2py.g1.arm.G1ArmActionClient`**

Controls the G1's arm actions.

- `ExecuteAction(action_id)`: Executes a pre-programmed arm action by its ID.
- `GetActionList()`: Retrieves a list of available arm actions and their corresponding IDs.

##### **`unitree_sdk2py.g1.audio.AudioClient`**

Manages audio and LED functionalities.

- `TtsMaker(text, speaker_id)`: Performs Text-to-Speech.
- `SetVolume(volume)` / `GetVolume()`: Controls speaker volume.
- `LedControl(R, G, B)`: Sets the color of an RGB LED on the robot.

---

#### 4.4. Unitree H1

##### **`unitree_sdk2py.h1.loco.LocoClient`**

Provides locomotion control for the H1 humanoid robot.

- This client is similar to the G1's `LocoClient`, with methods like `SetFsmId`, `SetVelocity`, `Damp`, `Start`, `StandUp`, and `Move`.

---

### 5. Low-Level Control

For more direct control, you can bypass the RPC clients and publish directly to DDS topics. This is intended for advanced users who need high-frequency control loops.

- **Topic for Sending Commands:** `"lowcmd"`
- **Topic for Receiving State:** `"rt/lowstate"`
- **Data Structures:**
  - `unitree_go.msg.dds_.LowCmd_`: The message structure for sending low-level commands. You must fill in the motor mode, position, velocity, kp, kd, and torque for each of the 20 motors.
  - `unitree_go.msg.dds_.LowState_`: The message structure containing detailed feedback from the robot, including IMU data, motor states, and battery status.
- **CRC (Cyclic Redundancy Check):** All `LowCmd` messages must have a valid CRC checksum. The SDK provides a utility for this.

**Example of Low-Level Publishing:**

```python
from unitree_sdk2py.core.channel import ChannelPublisher
from unitree_sdk2py.idl.unitree_go.msg.dds_ import LowCmd_
from unitree_sdk2py.utils.crc import CRC
import unitree_go2_const as go2

# After ChannelFactoryInitialize()
pub = ChannelPublisher("lowcmd", LowCmd_)
pub.Init()
crc_calculator = CRC()

cmd = LowCmd_() # Creates an empty command message

# Example: Set torque for one motor
cmd.motor_cmd[go2.LegID["RL_2"]].mode = 0x01  # Torque mode
cmd.motor_cmd[go2.LegID["RL_2"]].tau = 1.0    # Target torque 1.0 N.m

# Calculate and set the CRC before sending
cmd.crc = crc_calculator.Crc(cmd)

# Publish the command
pub.Write(cmd)
```

---

## The Ultimate Developer's Guide to `unitree_sdk2py`

This document is a deep dive into the components, functions, and data structures available in the `unitree_sdk2py` package.

### 1. SDK Initialization (Mandatory First Step)

Before any communication can occur, you must initialize the DDS Channel Factory. This configures the networking backbone for the entire SDK.

#### `ChannelFactoryInitialize()`

Initializes the global DDS communication environment.

- **Signature:** `ChannelFactoryInitialize(id: int, networkInterface: str) -> None`
- **Parameters:**
  - `id` (`int`): The DDS Domain ID. This should almost always be `0`.
  - `networkInterface` (`str`): **Crucial.** The name of the network interface on your computer that is connected to the robot's network. Examples: `"eth0"`, `"enp3s0"`, `"enx000ec6768747"`.
- **Returns:** `None`.
- **Usage:**

  ```python
  from unitree_sdk2py.core.channel import ChannelFactoryInitialize

  # This line must be run once at the start of your application.
  ChannelFactoryInitialize(0, "enp3s0")
  ```

---

### 2. The Base Client: Shared Functionality

All service-specific clients (like `SportClient`, `VideoClient`, etc.) inherit from the base `Client` class and share this common functionality.

#### `Client` (Base Class)

- **Constructor:** `Client(serviceName: str, enableLease: bool = False)`
  - `serviceName` (`str`): The name of the service to connect to (e.g., `"sport"`, `"videohub"`).
  - `enableLease` (`bool`): If `True`, the client will automatically try to acquire and maintain an exclusive control lease for the service. **Recommended for motion control.**

#### Common Methods

- **`Init() -> None`**

  - Registers the client's APIs and prepares it for communication. Must be called after the constructor.

- **`SetTimeout(timeout: float) -> None`**

  - Sets the time in seconds that the client will wait for a response from the robot before giving up. Default is typically 1.0s.

- **`GetApiVersion() -> str`**

  - Returns the version string of the client-side SDK package (e.g., `"1.0.0.1"`). Useful for debugging.

- **`GetServerApiVersion() -> tuple[int, str]`**

  - Queries the robot for the version of the service it's running. This is a critical check for compatibility.
  - **Returns:** A tuple `(code, version_string)`.
    - `code` (`int`): Status code. `0` on success.
    - `version_string` (`str`): The API version from the robot's server.

- **`WaitLeaseApplied() -> None`**

  - If the client was initialized with `enableLease=True`, this method will block execution until a control lease has been successfully granted by the robot.

- **`GetLeaseId() -> int`**
  - Returns the integer ID of the current lease, or `0` if no lease is held.

---

### 3. High-Level RPC Clients

These clients provide a simple, function-call interface for controlling the robot.

#### 3.1. Motion Switcher (`unitree_sdk2py.comm.motion_switcher.MotionSwitcherClient`)

**This is one of the most important clients.** It manages which system has control over the robot's motion. You **must** use this to gain control before using other motion clients.

- **`SelectMode(nameOrAlias: str) -> tuple[int, dict]`**

  - Requests control for a specific mode.
  - **Parameter:** `nameOrAlias` (`str`): The mode to switch to. For high-level motion, use `"sport"`. For low-level control, you must first `ReleaseMode()`.
  - **Returns:** A tuple `(code, message)`. `code` is `0` on success.

- **`ReleaseMode() -> tuple[int, None]`**

  - Releases control, allowing other systems (like the physical remote controller) to take over.
  - **Crucial for safety and proper shutdown.** Always call this when your program finishes, preferably in a `finally` block.
  - **Returns:** A tuple `(code, None)`.

- **`CheckMode() -> tuple[int, dict]`**
  - Checks which mode is currently active.
  - **Returns:** A tuple `(code, result_dict)`. If a mode is active, `result_dict` will contain its name (e.g., `{'name': 'sport'}`).

#### 3.2. Sport Client (e.g., `unitree_sdk2py.go2.sport.SportClient`)

Provides high-level motion commands. The available functions depend on the robot model.

- **Signature Pattern:** Most methods return an `int` status code, where `0` indicates the command was successfully _received_ by the robot. A non-zero code indicates an error.

- **State Changes:**

  - `Damp() -> int`: Puts motors in a zero-torque, compliant state.
  - `StandUp() -> int`: Commands the robot to stand.
  - `StandDown() -> int`: Commands the robot to lie down.
  - `BalanceStand() -> int`: Enters a balancing stance.
  - `StopMove() -> int`: Halts any active locomotion.

- **Locomotion:**

  - `Move(vx: float, vy: float, vyaw: float) -> int`
    - Commands continuous movement with specified linear and angular velocities. This is a non-blocking, "fire and forget" command. The robot will continue moving until a `StopMove()` command or a new `Move()` command is issued.
    - **Parameters:**
      - `vx`: Forward velocity in m/s.
      - `vy`: Sideways (lateral) velocity in m/s.
      - `vyaw`: Rotational (yaw) velocity in rad/s.

- **Pre-Programmed Actions (Examples from Go2):**
  - `BackFlip() -> int`
  - `Hello() -> int`
  - `HandStand(flag: bool) -> int`
  - **Note:** The availability of these actions is highly dependent on the robot model (Go2 vs. Go2W) and edition (Air, Pro, Edu). Expect `3203` errors if an action is not supported.

#### 3.3. Video Client (e.g., `unitree_sdk2py.go2.video.VideoClient`)

Fetches image data from the robot's cameras.

- **`GetImageSample() -> tuple[int, bytes]`**

  - Captures a single frame from the camera service.
  - **Returns:** A tuple `(code, image_data)`.
    - `code` (`int`): `0` on success.
    - `image_data` (`bytes`): A byte array containing the raw data of a **JPG-encoded image**.
  - **Usage:**

    ```python
    import cv2
    import numpy as np

    code, data = video_client.GetImageSample()
    if code == 0:
        # Convert the bytes to a numpy array
        image_array = np.frombuffer(data, dtype=np.uint8)
        # Decode the JPG data into an image
        image = cv2.imdecode(image_array, cv2.IMREAD_COLOR)
        if image is not None:
            cv2.imshow("Robot View", image)
            cv2.waitKey(1)
    ```

#### 3.4. Robot State Client (e.g., `unitree_sdk2py.go2.robot_state.RobotStateClient`)

Manages and queries the status of different services on the robot.

- **`ServiceList() -> tuple[int, list[ServiceState]]`**
  - Retrieves a list of all services on the robot.
  - **Returns:** A tuple `(code, service_list)`.
    - `service_list` (`list`): A list of `ServiceState` objects.
  - **`ServiceState` Object Attributes:**
    - `name` (`str`): The name of the service (e.g., "sport").
    - `status` (`int`): The current status (e.g., active, inactive).
    - `protect` (`bool`): Whether the service is protected from being switched off.

---

### 4. Low-Level Control (Publisher/Subscriber)

For advanced users requiring high-frequency, real-time control.

#### 4.1. Subscribing to Robot State (`rt/lowstate`)

You receive detailed robot state by subscribing to this topic.

- **Topic:** `"rt/lowstate"`
- **Data Structure:** `unitree_go.msg.dds_.LowState_` (for Go2/B2) or `unitree_hg.msg.dds_.LowState_` (for G1/H1)
- **Key `LowState_` Attributes:**
  - `imu_state` (`IMUState_`): IMU data.
    - `quaternion` (`array[float, 4]`): Orientation as (w, x, y, z).
    - `gyroscope` (`array[float, 3]`): Angular velocity in rad/s.
    - `accelerometer` (`array[float, 3]`): Linear acceleration in m/s².
  - `motor_state` (`array[MotorState_, 20]`): An array of motor states, one for each joint.
    - `q` (`float`): Position in radians.
    - `dq` (`float`): Velocity in rad/s.
    - `tau_est` (`float`): Estimated torque in N·m.
  - `foot_force` (`array[int, 4]`): Raw sensor values for foot contacts.
  - `power_v` (`float`): Battery voltage.
  - `power_a` (`float`): Battery current.
- **Usage:**

  ```python
  from unitree_sdk2py.core.channel import ChannelSubscriber
  from unitree_sdk2py.idl.unitree_go.msg.dds_ import LowState_

  def state_handler(msg: LowState_):
      # This function will be called every time a new state message is received
      print(f"IMU Roll: {msg.imu_state.rpy[0]:.2f}, Motor 0 Pos: {msg.motor_state[0].q:.2f}")

  # After ChannelFactoryInitialize()
  state_subscriber = ChannelSubscriber("rt/lowstate", LowState_)
  state_subscriber.Init(state_handler, queueLen=10)

  # Keep the script running to receive messages
  while True:
      time.sleep(1)
  ```

#### 4.2. Publishing Low-Level Commands (`rt/lowcmd`)

You send direct motor commands by publishing to this topic.

- **Topic:** `"rt/lowcmd"`
- **Data Structure:** `unitree_go.msg.dds_.LowCmd_`
- **Key `LowCmd_` Attributes:**
  - `motor_cmd` (`array[MotorCmd_, 20]`): An array of commands for each motor.
  - **The `MotorCmd_` Object:**
    - `mode` (`uint8`): The control mode for the motor.
      - `0x01`: Position-velocity control (sometimes called servo mode).
      - `0x0A`: Position-velocity control with forward torque. **This is the recommended mode for most low-level control.**
    - `q` (`float`): The target position in radians.
    - `dq` (`float`): The target velocity in rad/s.
    - `kp` (`float`): The proportional gain for the position controller.
    - `kd` (`float`): The derivative gain for the position controller.
    - `tau` (`float`): A feedforward torque in N·m.
  - `crc` (`uint32`): **Mandatory.** The CRC checksum of the command message.

### 5. Essential Utility Modules (`unitree_sdk2py.utils`)

#### `CRC`

A singleton class for calculating the required checksum for low-level commands.

- **`Crc(msg: idl.IdlStruct) -> int`**
  - Takes a `LowCmd_` object as input.
  - Returns the calculated `uint32` CRC value.
- **Usage:**

  ```python
  from unitree_sdk2py.utils.crc import CRC

  crc_calculator = CRC()
  low_cmd_object = unitree_go_msg_dds__LowCmd_()
  # ... populate your low_cmd_object with motor commands ...

  low_cmd_object.crc = crc_calculator.Crc(low_cmd_object)
  publisher.Write(low_cmd_object)
  ```

#### `RecurrentThread`

A helper class for running a function at a fixed interval. It is more precise than a `while True: time.sleep()` loop, making it ideal for control applications.

- **Constructor:** `RecurrentThread(interval: float, target: Callable, ...)`
- **Usage:**

  ```python
  from unitree_sdk2py.utils.thread import RecurrentThread

  def my_control_loop():
      # ... calculate and publish your command ...
      print("Control loop running...")

  # Create a thread that runs my_control_loop every 0.002 seconds (500Hz)
  control_thread = RecurrentThread(interval=0.002, target=my_control_loop)
  control_thread.Start()
  ```

### 6. Common Error Codes

When an RPC call fails, the first element of the returned tuple is an error code. Here are the most common ones:

| Code     | Constant Name                 | Meaning & Solution                                                                                                                                                                                                                                                                             |
| :------- | :---------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **0**    | `RPC_OK`                      | **Success.** The command was received and accepted.                                                                                                                                                                                                                                            |
| **3104** | `RPC_ERR_CLIENT_API_TIMEOUT`  | **Timeout.** The robot did not respond in time. <br/>**Solution:** Check your network connection, IP address, and network interface name. Ensure the robot is powered on.                                                                                                                      |
| **3203** | `RPC_ERR_SERVER_API_NOT_IMPL` | **API Not Implemented.** The robot's firmware does not support this specific function. <br/>**Solution:** You are likely using an example for the wrong robot model (e.g., a Go2 command on a Go2W) or your robot's firmware is too old. Use the correct examples and stick to basic commands. |
| **3205** | `RPC_ERR_SERVER_LEASE_DENIED` | **Lease Denied.** You tried to issue a command without having the control lease. <br/>**Solution:** Ensure you use the `MotionSwitcherClient` to `SelectMode("sport")` before sending motion commands.                                                                                         |
