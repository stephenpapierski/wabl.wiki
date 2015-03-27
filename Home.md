#What is WABL?
WABL is the Wheeled Autonomous Balancing Limb.

This is an undergraduate engineering project at Taylor University with the design and analysis primarily performed by:
+ Andrew Krock (<a href="https://github.com/ajkrock93" target="_blank">ajkrock93</a>)
+ Britton Finley
+ Christopher Shelor
+ Jonathan Wheeler
+ Josiah Steckenrider
+ Stephen Papierski (<a href="https://github.com/stephenpapierski" target="_blank">stephenpapierski</a>)

### Problem Statement
The goal of this project is to design and build a wheeled inverted pendulum, balancing about a single axis and limited to one-dimensional translational movement.  Such a pendulum ought to stabilize in both angle and position within a reasonable time frame as well as minimize power consumption.
### Proposal
This project will involve the use of an LQR control system to drive an electric motor in order to stabilize an intrinsically unstable system. The desired states (pendulum angle, position, and rotational as well as translational velocities) will be acquired and desired inputs computed in discrete time. By making use of state feedback and modern control theory, the full system will be implemented digitally.
### Requirements
+ It shall be at least 36” tall
+ With no external disturbance, it shall maintain a pendulum angle of less than or equal to one degree
+ With no external disturbance, it shall maintain an x position of less than or equal to 5 centimeters from x=0
+ It should have a battery life of at least 1 hour under stable conditions
+ It should have a battery life of at least 15 minutes under continuous duress
+ It shall stop attempting to correct if phi exceeds 25 degrees
+ It shall be able to withstand tipping over without damage that affects operation of the device
+ The motor driver shall remain functional while the unit is running