# <span style="color:blue">Interactions</span>

This section of the wiki is used to collect any hint and tricks which can be helpful in the usage of the ***HORME*** toolbox.

The current tips are:

- **Intensities normalization**: how to make more 3D brains with colored links among channels within the same color scale.

- **Show the brain in different positions simultaneously**: how to save a single image containing the same brain in different positions

However, you can always have a look to the [commands section](https://github.com/smlacava/Horme/wiki/Commands) in order to take a look to the normal usage of this toolbox.

<br><br>

## **Intensities normalization**

If you have to create more 3D brains representing the links between the various pair of channels, and you want to represent them with the same color scale (i.e. a color must represent the same value in all the figures), after having defined the intensity array containing a value for each of the links which have to be drawn, you can simply add a the maximum absolute value (or even a value greater than it) as last element of the *intensities* array.

Hence, recalling that the API of the toolbox is the following:

<p align="center">
<b>brain3D(chanlocs, highlight, second_highlight, show_labels, links, intensities)</b>
</p>

And that you have to use an *intensities* array in which each element correspond to an element of the *links* array, in the same order, you can simply concatenate in line a value not corresponding to any link which is the greatest absolute value among all the considered figures:

<p align="center">
<b>intensities = [intensities, value];</b>
</p>

Note that if you choose to use a column array for the intensities, you have to use instead:

<p align="center">
<b>intensities = [intensities; value];</b>
</p>

In this way, when the colors will be mapped, the mapping will use that value as corresponding to the color related to the maximum possible value, and the corresponding negative value to the color related to the minimum one, while the other colors will be scaled accordingly.

Now, it is finally possible to write down a simple code as example, which in this case is related to three previously defined conditions which have to be represented, all related to the same links but with different *intensities* (*intensities_1*, *intensities_2* and *intensities_3*):

<br>

<p>
 &nbsp; &nbsp; &#35; First of all, we have to find the maximum absolute value among all the intensities arrays

 &nbsp; &nbsp; value = max(abs(intensities_1));

 &nbsp; &nbsp; value = max([value, max(abs(intensities_2))]);

 &nbsp; &nbsp; value = max([value, max(abs(intensities_3))]);

 &nbsp; &nbsp; &#35; Then we have to concatenate this value to each of the intensities array

 &nbsp; &nbsp; intensities_1 = [intensities_1, value];

 &nbsp; &nbsp; intensities_2 = [intensities_2, value];

 &nbsp; &nbsp; intensities_3 = [intensities_3, value];
 
 &nbsp; &nbsp; &#35; Finally, we can show these conditions with the same scale of colors

 &nbsp; &nbsp; brain3D(chanlocs, highlight, second_highlight, show_labels, links, intensities_1)

 &nbsp; &nbsp; brain3D(chanlocs, highlight, second_highlight, show_labels, links, intensities_2)

 &nbsp; &nbsp; brain3D(chanlocs, highlight, second_highlight, show_labels, links, intensities_3)

</p>

<br><br>


## Show the brain in different positions simultaneously

The [save_brain_positions](https://github.com/smlacava/Horme/blob/main/Utility/save_brain_positions.m) function, contained in the [Utility](https://github.com/smlacava/Horme/blob/main/Utility) folder of this repository, allows to save a single image representing the brain, with the eventual links and highlighted channels, in five different positions (top, left, right, front and back), such as in the following example:


<p align="center">
  <img src="https://github.com/smlacava/Horme/blob/main/Images/positions.jpg" width="800" title="3D brain">
</p>

The function can be used as:

<p align="center">
<b>save_brain_positions(imageDir, imageName, chanlocs, highlight, second_highlight, show_labels, links, intensities)</b>
</p>

The *imageDir* input argument represents the directory, with its path, in which the resulting image has to be saved, while *imageName* is the name of the image itself (without extension). The other input arguments are the same of the toolbox, so you can simply find their meaning in the [Commands section](https://github.com/smlacava/Horme/wiki/Commands) of this wiki.

**Note that the script will save and then delete at the end of the process an image for each position (aux_top.jpg, aux_left.jpg, aux_right.jpg, aux_front.jpg and aux_back.jpg), so avoid having the some images with those names in the destination folder or they will be overwritten and then deleted!**

