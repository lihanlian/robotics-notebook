---
title: Odometry
parent: Navigation
nav_order: 1
---

# Odometry
{: .no_toc }

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## ▪ Overview
{: #overview }

Odometry estimates the change in a robot's position and orientation between observations. Starting from a known or assumed pose, the robot applies each motion estimate to the previous pose. This process is called **dead reckoning**.

Suppose a robot drives around a room and returns to its starting point. Its estimated trajectory may end a few centimetres away because small errors accumulate with each update. This growing discrepancy is called **drift**.

## ▪ Wheel Odometry
{: #wheel-odometry }

Consider a differential-drive robot with wheel radius $$r$$ and distance $$b$$ between the wheels. Over a short interval, the encoders measure the left and right wheel rotations $$\Delta\phi_L$$ and $$\Delta\phi_R$$ in radians. Taking forward rotation as positive on each wheel and assuming rolling without slipping, the signed wheel displacements are

$$
\Delta s_L = r\Delta\phi_L,
\qquad
\Delta s_R = r\Delta\phi_R.
$$

The average of the two displacements gives the signed distance travelled by the midpoint of the axle. Their difference determines the change in heading, with a left turn taken as positive.

$$
\Delta s = \frac{\Delta s_R+\Delta s_L}{2},
\qquad
\Delta\theta = \frac{\Delta s_R-\Delta s_L}{b}.
$$

For example, if the wheels are 0.40 m apart and the left and right wheels travel 0.18 m and 0.22 m, the robot travels 0.20 m along an arc and turns 0.10 rad to the left.

Let $$(x_k,y_k,\theta_k)$$ be the pose of the axle midpoint at step $$k$$. For a small turn, approximate the direction of travel by the heading halfway through the turn, $$\theta_m=\theta_k+\Delta\theta/2$$. Projecting the displacement onto the two axes of the odometry frame gives

$$
\begin{aligned}
x_{k+1} &\approx x_k + \Delta s\cos\theta_m, \\
y_{k+1} &\approx y_k + \Delta s\sin\theta_m, \\
\theta_{k+1} &= \theta_k + \Delta\theta.
\end{aligned}
$$

If one wheel spins in place, its encoder reports rotation even though the wheel has made no forward progress. The resulting heading error affects later position estimates because each new displacement is projected along the estimated heading.

## ▪ Types of Odometry
{: #types-of-odometry }

Visual odometry can estimate camera motion by [tracking features]({% link docs/SLAM/frontends/visual-features.md %}) across images. LiDAR odometry uses [scan matching]({% link docs/SLAM/frontends/scan-matching.md %}) to align overlapping range measurements. Each of these methods, like wheel odometry, can incorporate an inertial measurement unit (IMU).

| Primary sensor | Without IMU | With IMU |
|:---------------|:------------|:---------|
| Wheel encoders | Wheel odometry (WO) | Wheel–inertial odometry (WIO) |
| Camera | Visual odometry (VO) | Visual–inertial odometry (VIO) |
| LiDAR | LiDAR odometry (LO) | LiDAR–inertial odometry (LIO) |

## ▪ Inertial Sensing and Sensor Fusion
{: #inertial-sensing-and-sensor-fusion }

An IMU measures angular velocity with gyroscopes and specific force with accelerometers. Integrating angular velocity estimates changes in orientation. Estimating displacement from accelerometer readings also requires accounting for orientation and gravity, then integrating acceleration to obtain velocity and position. Even a small sensor bias can lead to substantial drift.

**Sensor fusion** combines measurements that constrain different aspects of the motion.

- **WIO** can use the gyroscope to estimate how much the robot turned when a wheel slipped.
- **VIO** uses inertial measurements to predict motion between images and visual observations to refine the estimate.
- **LIO** can use the IMU to compensate for motion while a LiDAR scan is being acquired, then refine the motion estimate by aligning scans.

An [extended Kalman filter]({% link docs/SLAM/backends/ekf.md %}) is one way to combine these predictions and observations while tracking their uncertainty.

## ▪ Odometry, Localization, and SLAM
{: #odometry-localization-and-slam }

- **Odometry** estimates motion relative to a local starting pose.
- **Localization** estimates the robot's pose within an existing map.
- **[SLAM]({% link docs/SLAM/index.md %})** estimates the robot's trajectory while building a map.

In the example of the robot driving around a room, a SLAM system can recognize the starting point through [loop-closure detection]({% link docs/SLAM/frontends/loop-closure.md %}). The resulting constraint allows the system to correct the estimated trajectory.

## ▪ Coordinate Frames in ROS
{: #coordinate-frames-in-ros }

ROS uses separate reference frames for continuous local motion and the robot's position in a map. The arrows below point from each parent frame to its child.

```text
map ────────────► odom ─────────► base_link
    Localization       Odometry
      or SLAM
```

- **`odom → base_link`** gives the pose of the robot base in the local odometry frame. This estimate is continuous but can drift over time.
- **`map → odom`** relates the local odometry frame to the map. Localization or SLAM updates this transform to correct the robot's pose in the map.

When the robot recognizes its starting point, its pose in `map` may change abruptly. Its pose in `odom` remains continuous, so a path-following controller can still measure how far the robot moved during the last control interval.

## ▪ References
{: #references }

- ROS 2 Control. [Wheeled Mobile Robot Kinematics](https://control.ros.org/jazzy/doc/ros2_controllers/doc/mobile_robot_kinematics.html).
- Wim Meeussen. [REP 105: Coordinate Frames for Mobile Platforms](https://reps.openrobotics.org/rep-0105/).
- [Nav2: State Estimation](https://docs.nav2.org/jazzy/getting_started/navigation_concepts/state_estimation/).
- <i class="fab fa-youtube" aria-hidden="true"></i> [Motion Models (Nived Chebrolu)](https://www.youtube.com/watch?v=IVTV7vJgIkU).
