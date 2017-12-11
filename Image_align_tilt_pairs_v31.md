

# !xmipp_image_align_tilt_pairs (v3.1)


## Usage

Center the tilted images of all tilted-untilted image pairs.    This program receives as input a metadata with two sets of images, untilted and tilted.    Untilted images must have been previously classified and aligned. Then, the tilted images    are aligned to their untilted versions. The alignment parameters from the classification plus    the alignment parameters from the tilted-untilted comparison are used to deduce the 3D alignment     parameters for the tilted images.

 __Parameters__

$``:            Input metadata with untilted and tilted images      $``:            Output metadata file with rotations & translations for 3D reconstruction.      $``:            2D average of the untilted images      $`--max_shift &lt;value`10&gt;     $``:            Stretch tilted image to fit into the untilted one.  Do it only with thin particles      $``:            Do not align tilted images to untilted ones.  Do not align if the quality of the tilted images is low.
## Examples and notes

To center tilted images allowing a maximum shift of 10 pixels:<pre>
xmipp_align_tilt_pairs -i class_00001@classes.xmd -o alignedImages.xmd --max_shift 10
</pre>
## User's comments


