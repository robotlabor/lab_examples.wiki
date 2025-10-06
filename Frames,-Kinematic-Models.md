# ROS 2 Kinematic Transform Nodes (Ackermann and Differential Drive)

This document describes two ROS 2 nodes that simulate robot kinematics and publish transforms (`tf`) for visualization and downstream processing:

- **Ackermann Steering TF Node**: car-like geometry; front wheels steer, all wheels roll.
- **Differential Drive TF Node**: two independently driven wheels; turning by differential speeds.

Both nodes:
- Subscribe to `cmd_vel` (`geometry_msgs/Twist`) for velocity inputs.
- Integrate a planar pose `(x, y, yaw)` in a fixed `map` frame.
- Broadcast `tf` frames for the robot base and wheels for RViz or other consumers.

---

## Common Requirements

- ROS 2 (rclpy)
- Packages: `geometry_msgs`, `tf2_ros`, `tf_transformations`
- Fixed frame: `map`
- Base frame: `base_link`  
  (Origin conventions described per node below.)

---

## 1) Ackermann Steering TF Node

### Purpose and Behavior

A simple Ackermann vehicle model that:
- Interprets `cmd_vel.linear.x` as forward speed \( v \) [m/s].
- Interprets `cmd_vel.angular.z` as **steering angle** \( \delta \) [rad], clamped to \([-\text{max\_steer}, +\text{max\_steer}]\).
- Updates the pose using the bicycle model:
  \[
  R = \frac{L}{\tan\delta}, \qquad \omega = \frac{v}{R},
  \]
  where \(L\) is the wheelbase and \(\omega\) is the yaw rate.
- Publishes `map → base_link` and per‑wheel frames. Front wheels steer about \(z\) and roll about \(y\); rear wheels roll about \(y\).

### Frame and Geometry Conventions

- `base_link` is located at the **rear axle center** (because rear wheels are at \(x=0\) and front wheels at \(x=L\)).
- Track width is the lateral distance between left/right wheels; left wheels are at \(+\,\text{track}/2\), right wheels at \(-\,\text{track}/2\).
- Wheel rolling axis is the local \(y\) axis; steering axis is \(z\).

### Parameters

- `wheelbase` \(L\) [m]: front–rear axle distance (default: 0.3)
- `track` [m]: left–right wheel separation (default: 0.2)
- `wheel_radius` \(r\) [m] (default: 0.05)
- `dt` [s]: integration period (default: 0.05)
- `max_steer` [rad]: steering limit (default: ±35°)

### Topics

- Subscribed: `/cmd_vel` (`geometry_msgs/Twist`)
  - `linear.x` → forward speed \(v\)
  - `angular.z` → requested steering angle \(\delta\) (clamped)

### Published `tf` Frames

- `map → base_link` (pose)
- `base_link → rear_left_wheel`, `rear_right_wheel` (roll about \(y\))
- `base_link → front_left_wheel`, `front_right_wheel` (steer about \(z\) then roll about \(y\))

### Kinematic Details

- Forward Euler integration:
  \[
  x \leftarrow x + v\cos(\psi)\,dt,\quad
  y \leftarrow y + v\sin(\psi)\,dt,\quad
  \psi \leftarrow \psi + \omega\,dt.
  \]
- Front wheel path radii:
  \[
  R_\text{left} = \sqrt{\bigl(R - \tfrac{\text{track}}{2}\bigr)^2 + L^2},\quad
  R_\text{right} = \sqrt{\bigl(R + \tfrac{\text{track}}{2}\bigr)^2 + L^2}.
  \]
  Corresponding wheel linear speeds are \(|\omega|R_\text{left/right}\) with the sign of \(v\); angular wheel speeds are divided by \(r\).


### Notes and Caveats

- The node assumes **no slip** and a flat plane.
- `cmd_vel.angular.z` is treated as **steering angle** for this node (not yaw rate). This differs from the typical interpretation in mobile bases; ensure your command source matches this convention.
- The quaternion multiplication order implements “steer first, then roll in the steered frame,” consistent with the code comments.

---

## 2) Differential Drive TF Node

### Purpose and Behavior

A planar differential drive model that:
- Interprets `cmd_vel.linear.x` as forward speed \( v \) [m/s].
- Interprets `cmd_vel.angular.z` as yaw rate \( \omega \) [rad/s].
- Computes left/right wheel linear speeds:
  \[
  v_l = v - \frac{b}{2}\,\omega,\qquad v_r = v + \frac{b}{2}\,\omega,
  \]
  where \(b\) is the track (wheel separation).
- Integrates pose with Euler method and publishes `map → base_link`, `base_link → left_wheel`, `base_link → right_wheel`.

### Frame and Geometry Conventions

- `base_link` is centered midway between the wheels on the axle line (rear/only axle).
- Left wheel is at \(+b/2\) in \(y\); right wheel at \(-b/2\).
- Wheels roll about their local \(y\) axes.

### Parameters

- `wheel_radius` \(r\) [m] (default: 0.05)
- `track` \(b\) [m] (default: 0.3)
- `dt` [s]: integration period (default: 0.05)

### Topics

- Subscribed: `/cmd_vel` (`geometry_msgs/Twist`)
  - `linear.x` → forward speed \(v\)
  - `angular.z` → yaw rate \(\omega\)

### Published `tf` Frames

- `map → base_link` (pose)
- `base_link → left_wheel`, `right_wheel` (roll about \(y\))

### Notes and Caveats

- Assumes **no slip** and a flat plane.
- `cmd_vel.angular.z` is the **yaw rate** for this node (the conventional interpretation).

---

## Running and Visualizing

### Launch

Assuming both scripts are in a ROS 2 Python package and installed with entry points:

```bash
# Ackermann
ros2 run <package_name> ackermann_tf

# Differential drive
ros2 run <package_name> diffdrive_tf
```

Alternatively, run as executable scripts if your environment is set appropriately.

### Send Test Commands

In separate terminals:

```bash
# For Ackermann (angular.z is steering angle, e.g., 0.3 rad)
ros2 topic pub -r 10 /cmd_vel geometry_msgs/Twist "{linear: {x: 0.5}, angular: {z: 0.3}}"

# For Differential Drive (angular.z is yaw rate, e.g., 0.6 rad/s)
ros2 topic pub -r 10 /cmd_vel geometry_msgs/Twist "{linear: {x: 0.4}, angular: {z: 0.6}}"
```

### RViz

1. Start RViz and set Fixed Frame to `map`.
2. Add a **TF** display to visualize the frames.
3. Optionally add **Axes** or **RobotModel** (if you provide URDF with matching frame names).

---

## Parameter Overrides

You can override parameters at runtime:

```bash
# Example: Ackermann with longer wheelbase and wider track
ros2 run <package_name> ackermann_tf --ros-args -p wheelbase:=0.45 -p track:=0.25 -p max_steer:=0.5235987756

# Example: Differential drive with different track and wheel radius
ros2 run <package_name> diffdrive_tf --ros-args -p track:=0.36 -p wheel_radius:=0.06
```

Or via YAML:

```yaml
# params.yaml
ackermann_tf:
  ros__parameters:
    wheelbase: 0.45
    track: 0.25
    wheel_radius: 0.05
    dt: 0.05
    max_steer: 0.5235987756

diffdrive_tf:
  ros__parameters:
    track: 0.3
    wheel_radius: 0.05
    dt: 0.05
```

```bash
ros2 run <package_name> ackermann_tf --ros-args --params-file params.yaml
ros2 run <package_name> diffdrive_tf  --ros-args --params-file params.yaml
```

---

## Limitations and Extensions

- The models neglect dynamics (no acceleration limits, tire slip, or compliance).
- Time integration is explicit Euler; small `dt` values reduce discretization error.
- For visualization with a URDF, ensure your wheel link names match:
  - Ackermann: `front_left_wheel`, `front_right_wheel`, `rear_left_wheel`, `rear_right_wheel`
  - Differential: `left_wheel`, `right_wheel`
- You can extend the nodes to:
  - Publish odometry (`nav_msgs/Odometry`) and a `map → odom` transform.
  - Accept wheel commands (RPM) and back‑compute \(v,\omega\).
  - Incorporate noise for realism in simulation.
