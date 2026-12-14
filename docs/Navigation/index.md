---
title: Navigation
nav_order: 4.5
nav_group: perception_navigation
has_toc: false
---

# Navigation
{: .no_toc }

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## ▪ Overview
{: #overview }

Navigation combines localization, planning, and feedback control to move a mobile robot through its environment. A goal specifies a desired pose in a reference frame. Waypoints can specify intermediate poses along the route.

## ▪ Components and Topics
{: #components-and-topics }

- [Odometry]({% link docs/Navigation/odometry.md %}) estimates how far the robot has travelled and how much it has turned between observations.
- [Occupancy Grids & Costmaps]({% link docs/Navigation/occupancy_grids_and_costmaps.md %}) describe where obstacles are and how much clearance a planner should allow around them.

A global planner finds a route to the goal. Local planning and path following use the robot's estimated motion and recent obstacle observations to adjust its commands. If the route becomes blocked, the robot may need to replan or perform a recovery behavior.

Goal tolerances specify how close the final position and heading must be to the requested pose. Travel time, path length, and minimum obstacle clearance help evaluate how the robot reached the goal.

## ▪ Related Foundations
{: #related-foundations }

- [SLAM]({% link docs/SLAM/index.md %}) estimates the robot's trajectory while building a map. A robot with an existing map can localize within it.
- [Motion Planning]({% link docs/Motion_Planning/index.md %}) covers algorithms for finding collision-free paths and trajectories.
- [Control]({% link docs/Control/index.md %}) explains how feedback reduces tracking errors during execution.

## ▪ References
{: #references }

- [Nav2: State Estimation](https://docs.nav2.org/jazzy/getting_started/navigation_concepts/state_estimation/).
- [Nav2: Environmental Representation](https://docs.nav2.org/jazzy/getting_started/navigation_concepts/environmental_representation/).
