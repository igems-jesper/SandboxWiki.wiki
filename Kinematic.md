## General
The kinematic consists of two rotating axes: major axis and minor axis.  
The major axis is mounted on the Z-axis. Its axis designator letter is A.  
The minor axis is mounted on the major axis. Its axis designator letter is B.

For the 5-axis kinematic four settings are used:
* MajorAxis - A 3D point (X, Y, Z)
* MajorAxisOrigin - A 3D vector (X, Y, Z)
* MinorAxis - A 3D point (X, Y, Z)
* MinorAxisOrigin - A 3D vector (X, Y, Z)

Here's an example from machine.ini
<pre>
[head0]
MajorAxis=0,-0.90631,-0.42262
MajorAxisOrigin=0,0,0
MinorAxis=1,0,0
MinorAxisOrigin=0,0,0
</pre>

## Disabling 5 axis kinematics
If you don't have a 5-axis kinematic mounted set the 'MotorIndices' of the A-axis and the 'MotorIndices' of the B-axis to '-1'.  
<pre>
[aaxis]
MotorIndices=-1
...
...
...
[baxis]
MotorIndices=-1
</pre>

## Common kinematics
Here's some settings showing commonly used 5 axis kinematics.  
### IGEMS Tilter
<pre>
MajorAxis=0,0.90631,0.42262
MajorAxisOrigin=0,0,0
MinorAxis=1,0,0
MinorAxisOrigin=0,0,0
</pre>