# Locating Fields

You should always grab these fields by where the name's displayed, not the space where it shows the value.

## Blink & Blink Intervals

First locate your Eye Manager node. It should be in your avatar > CenteredRoot > RootNode > [Your Armature] > Navigate down till you find the Head node > Eye Manager
The Blink fields should be set to their respective eye close override inside the Eye Manager component. The Blink Interval fields should be right below them.

![image](https://github.com/Ruzeh3D/NeosWCFaceTrack/blob/master/Images/locateBlink.png)

## Gaze

The Gaze field must be set by dragging the Eye Manager's rotation inside it.

![image](https://github.com/Ruzeh3D/NeosWCFaceTrack/blob/master/Images/locateGaze.png)

## Head Proxy's Target Rotation

The Head Proxy's Target can be located in your avatar > Head Proxy > Target. You need the Rotation of the Target node.

![image](https://github.com/Ruzeh3D/NeosWCFaceTrack/blob/master/Images/locateHeadProxyTarget.png)

## IK Solver Head Target

The VRIK component should be located inside of your avatar's node. The required field is inside the 'spine' section.

![image](https://github.com/Ruzeh3D/NeosWCFaceTrack/blob/master/Images/locateIKTarget.png)