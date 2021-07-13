# <span style="color:blue">Interactions</span>

Currently, ***HORME*** allows two types of manual interactions, though either a mouse or a touchpad:

- **Hold down and drag**: it makes the brain rotating in the tridimensional space

- **Double-click**: it makes the brain returning to the starting position (posterior view)

- **Arrows**: they allows to rotate the brain as in the first interaction

In the latter case, it could be needed to adjust the light to a better visualization (it is automatically performed in the first case), simply by passing the cursor on the brain.

<br><br>

However, the user can also use the *view* command, allowing to set the visualization angle through the command window, setting both the angle related to the horizontal plane and the one related to the vertical plane.

<p align="center">
<b>view([horizontal_angle, vertical_angle])</b>
<p>

Some examples are:
- **view([0, 0])**: posterior view
- **view([90, 0])**: right view
- **view([180, 0])**: frontal view
- **view([270, 0])**: left visual
- **view([0, 90])**: top view
- **view([0, 180])**: bottom view