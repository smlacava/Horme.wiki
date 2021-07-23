# <span style="color:blue">Commands</span>

***HORME*** makes use of a single command, *brain3D*, and the various functionalities are used depending on which parameters are used:

<p align="center">
<b>brain3D(chanlocs, highlight, second_highlight, show_labels, links, intensities)</b>
</p>

The following paragraphs shows the various possible configurations.

<br><br>

# Show brain only - no parameters

It is always possible to use the *brain3D* command without any parameter:

<p align="center">
<b>brain3D()</b>
</p>

In this case, only the brain will be shown, allowing to manually rotate it.

<p align="center">
  <img src="https://github.com/smlacava/Horme/blob/main/Images/brain.png" width="600" title="3D brain">
</p>

<br><br>

# Show electrodes - 1 to 3 parameters

HORME allows to display the eventually used set of electrodes, by making use of the first parameter, *chanlocs*:

<p align="center">
<b>brain3D(chanlocs)</b>
</p>

The chanlocs parameter must be a structure with at least four fields:
- A labels field, containing the names of the electrodes
- The X, Y and Z fields which represent the related XYZ coordinates
An example of this structure is contained within the https://github.com/smlacava/Horme/chanlocs.mat file provided by the toolbox.


These electrodes, in black by default, can also be highlighted, by choosing which of them have to be colored in red through the *highlight* parameter, represented by a structure in the same format of the chanlocs one, containing information about the electrodes which have to be highlighted in red:

<p align="center">
<b>brain3D(chanlocs, highlight)</b>
</p>

It is also possible to highlight some of them in blue, through a third parameter, *second_highlight*:

<p align="center">
<b>brain3D(chanlocs, highlight, second_highlight)</b>
</p>

<p align="center">
  <img src="https://github.com/smlacava/Horme/blob/main/Images/highlight.png" width="600" title="Electrodes">
</p>

In order to avoid highlighting them when using the command with more parameters, it is simply possible to assign an empty array to these parameters:

<p align="center">
<b>brain3D(chanlocs, [ ], [ ], ...)</b>
</p>

<br><br>

# Show labels - 4 parameters

Optionally, this toolbox is also able to show the labels associated to each electrode by using the fourth parameter, *show_labels*:

<p align="center">
<b>brain3D(chanlocs, highlight, second_highlight, show_labels)</b>
</p>

This parameter can assume two values:
- **0**, in order to avoid showing labels (it is the default value)
- **1**, in order to show labels

<p align="center">
  <img src="https://github.com/smlacava/Horme/blob/main/Images/labels.png" width="600" title="Labels">
</p>

<br><br>

# Show links - 5 parameters

Another functionality of this tool is to link pairs of electrodes, through the fifth parameter, *links*:

<p align="center">
<b>brain3D(chanlocs, highlight, second_highlight, show_labels, links)</b>
</p>

This parameter must be a string matrix in which on each row contains the pair of names of the electrodes which have to be linked, as in the following example:

|     |     |
| --- | --- |
| "FZ" | "CZ" |
| "Fp1" | "T3" |
| "O1"  | "O2" |
| ... | ... |

<p align="center">
  <img src="https://github.com/smlacava/Horme/blob/main/Images/links.png" width="600" title="Links">
</p>

<br><br>

# Show links intensities - 6 parameters

The last available functionality is the possibility to draw colored links, rather black ones, through the last parameter, *intensities*:

<p align="center">
<b>brain3D(chanlocs, highlight, second_highlight, show_labels, links, intensities)</b>
</p>

This parameter must be an unidimensional array (either a column array or a row one), composed of real numbers, one for each pair of links, as in the following example:

<p align="center">
<b>intensities = [1, 1.5, -4, -5, 0.67, 0]</b>
</p>

These values will be mapped in the [jet colormap](https://it.mathworks.com/help/matlab/ref/jet.html), centered towards 0 and normalized by the highest absolute value (*intensities = intensities/max(abs(intensities)))*). For example, an intensity with a strongly positive value will be represented as a red link, while a strongly negative value will generate a blue link.

<p align="center">
  <img src="https://github.com/smlacava/Horme/blob/main/Images/intensities.png" width="600" title="Links">
</p>