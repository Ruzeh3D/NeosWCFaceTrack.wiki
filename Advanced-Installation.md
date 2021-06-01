# Locating Fields

You should always grab these fields by where the name's displayed, not the space where it shows the value.

## Blink & Blink Intervals

First locate your Eye Manager node. It should be in your avatar > CenteredRoot > RootNode > [Your Armature] > Navigate down till you find the Head node > Eye Manager
The Blink fields should be set to their respective eye close override inside the Eye Manager component. The Blink Interval fields should be right below them.

![](https://github.com/Ruz-eh/NeosWCFaceTrack/tree/master/Images/locateBlink.png)

## Gaze

The Gaze field must be set by dragging the Eye Manager's rotation inside it.

## IK Solver Head Target

The VRIK component should be located inside of your avatar's node. The required field should be visible then.