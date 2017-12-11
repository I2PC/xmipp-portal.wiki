

# !xmipp_transform_adjust_volume_grey_levels (v3.0)


## Usage

Search for a linear transformation of the gray values of a volume so that the    error between the theoretically projected images and the experimental images    is minimized. This program must be used before computing the Volumetric SSNR    if the reconstruction algorithm scales the output volume differently.

 __See also__ [[Resolution_ssnr_v3]]

 __Parameters__

$``:            Volume to adjust its range.      $``:            Set of projections of the volume.      $`-o, --output &lt;volume_file`&gt;     $``:            Optimize the linear transformation. By default, keep the initially computed.      $`--probb_eval &lt;p`0.2&gt;
## Examples and notes

Adjust a volume to a set of images:<pre>
xmipp_adjust_volume_grey_levels -i input_volume.vol -m experimental.sel -o output_volume.vol 
</pre>
## User's comments


