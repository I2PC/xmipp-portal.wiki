

# !xmipp_show (v3.0)


## Usage

Provides a Graphical User Interface for visualization and manipulation of    Electron Microscopy Single Particle Images. The program can show images,    volumes, stacks or selfiles. Also are provided some specific visualizations    (like som, cl2d, spectra...etc)

 __Parameters__

$``:            Input files: accept images, volumes, stacks or metadatas      $ or``:            Input PSDs (in image format)      $ or``:            Spectra .dat file      $ or``:            SOM images      $ or``:[[CL2D]] images      $ or``:            SOM spectra      $`` ( requires --spectsom ):            Original data      $`` ( requires --cl2d ):            Filter suffix for the[[CL2D]]      $`--dim &lt;w`10&gt; &lt;h=10&gt;     $``:            Normalize all the volumes or images with the same factors      $``:            Only for sel mode, show all images even if sel` -1`:            Check file change, NOT for sel files      $``:            Do not apply transformations of 2D-images stored in metadata
## Examples and notes

__Showing Selfiles__

If a selection file is selected as described above, the main window with the visualized images appears:

<img src="http://xmipp.cnb.csic.es/twiki/pub/Xmipp/Show/showsel_main.gif"/>

The window visualizes each individual image and its label.

_Controls_

<table>
  <tr>
  <th>
Combination  </th>
  <th>
Operation  </th>
  </tr>
  <tr>
    <td>
      `Ctrl +`__or__`Ctrl P`
    </td>
    <td>
      Double the size of the images
    </td>
  </tr>
  <tr>
    <td>
      `Ctrl -`__or__`Ctrl M`
    </td>
    <td>
      Half the size of the images
    </td>
  </tr>
  <tr>
    <td>
      `Spacebar`__or__`Mouse double click`
    </td>
    <td>
      Mark/Unmark individual images
    </td>
  </tr>
  <tr>
    <td>
      `F1`__or__`Mouse right click`
    </td>
    <td>
      Pop-up menu
    </td>
  </tr>
</table>
By right-clicking on any place in the window area a pop-up menu is shown showing four options:`File`,`Options`,`Help` and`Quit`.

_File_

The file menu contains two options:`Open` and`Save`.



* `Open` An open window appears to allow selection of desired sel file.
* `Save` Use Save option to save marked images in the sel file in different ways:
  * `As discarded` Marked images will be saved in the current sel file as discarded (labeled as`-1`). Xmipp programs will ignore discarded images in their processing. This option is useful when bad images are marked to be eliminated from the population, specially after selecting them from a micrograph.
  * `As active and the rest as discarded` Marked images will be saved in the current sel file as active (labeled as`1`) and the rest as discarded (labeled as`-1`). Xmipp programs will ignore discarded images in their processing. This option is useful when only good images are marked to eliminate the rest from the population, specially after selecting them from a micrograph.
  * `In a new sel file` The marked images will be saved as active (labeled as`1`) in a new sel file. The unmarked images will be ignored when saving



_Options_

The`Options` menu contains important set of operations that can be applied to the whole set of images, mainly for information and visualization purposes:

<img src="http://xmipp.cnb.csic.es/twiki/pub/Xmipp/Show/showsel_ave.gif"/>

The options in the menu are the following:



* `Select All` Mark all the images
* `Unselect All` Unmark all the images
* `Individual normalization` Each image is individually normalized (scaled to the`0..255` range) for visualization purposes. This option is set by default
* `Global normalization` All the images are normalized (scaled to the`0..255` range) according to the minimum and maximum pixel value of the whole set. This option is useful mainly for visualization purposes
* `Show Labels` and`Hide Labels` These options allow showing and hiding each image's label
* `Show Image name as labels` The name of each image is used as label (default)
* `Show Sel status as labels` The status of each image is used as label. The status can be either`A` (Active) or`D` (Discarded)
* `View Stats` This option will take all the marked images and calculate the average and standard deviation Images. The resulting images will show up in a new window:
* `Show sel statistics` This option will calculate the selfile statistics according to the status of the images (% of active images and percent of discarded images). It is useful to know exactly how many images were discarded by a certain process in Xmipp



_Help_

Shows important information about this program.

_Quit_

Close all windows and quit the program

__Showing Volumes__

If a volume file is selected as described above, the main window with the visualized images appears:

<img src="http://xmipp.cnb.csic.es/twiki/pub/Xmipp/Show/showvol_main.gif"/>

This window shows the slices of the volume along the Z axis. If you press the left mouse button on some volume point, then the physical coordinate, the logical coordinate and the voxel value at that point is shown on the bottom label. If the`-poll` option is used, the program will check automatically for file changes. If the file on disk changes, the new volume will be automatically loaded.

An alternative for volume visualization is the program&nbsp;<a href="http://www.rbvi.ucsf.edu/chimera/">chimera</a>. Xmipp volumes have extension xmp or vol by default. Chimera will recognize them if you modify the file named fileformats.py (located in my computer at /usr/local/chimera/share/VolumeData/) So that the line

`('SPIDER volume data', 'spider', ['spider'], ['spi']),`

looks like

`('SPIDER volume data', 'spider', ['spider'], ['spi','vol','xmp']),`

__Showing Images__

If an image file is selected as described above, the main window with the visualized images appears:

<img src="http://xmipp.cnb.csic.es/twiki/pub/Xmipp/Show/showimg_main.gif"/>

As shown in the picture, in the status bar at the bottom reflects information about the image. First the "real" pixel coordinates and its real density values are shown`(37,4) = 0.586`. After that, the real image dimension is shown (in this case`70x70`) and at the end, within brackets, the actual widget dimension`280x280`.

By right-clicking on any place in the window area a pop-up menu is shown showing three options:`File`,`Options` and`Help`



* `File` will allow the loading of a new image, saving the current image (Spider and Bitmap image format are supported) and Printing.



<img src="http://xmipp.cnb.csic.es/twiki/pub/Xmipp/Show/showimg_file.gif"/>

In addition, by left-clicking over the image and moving the mouse, some measures along the image can be carried out:

<img src="http://xmipp.cnb.csic.es/twiki/pub/Xmipp/Show/showimg_measure.gif"/>



* `Options/Set spacing` With this option the spacing of the image can be set. The spacing is given in Angstoms/pixel. The measures given in the image will use this spacing value. By default, the spacing is set to 1



<img src="http://xmipp.cnb.csic.es/twiki/pub/Xmipp/Show/showimg_help.gif"/>



* `Help` will show information about the supported commands:



<img src="http://xmipp.cnb.csic.es/twiki/pub/Xmipp/Show/showimg_help.gif"/>
## User's comments


