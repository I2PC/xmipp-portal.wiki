

## adjust_volume_grey_levels


### Purpose

This utility searches for a linear transformation of the gray values of a volume so that the error between the theoretically projected images and the experimental images is minimized. This program must be used before computing the Volumetric SSNR if the reconstruction algorithm scales the output volume differently.
### Usage


```

$ adjust_volume_grey_levels [selfile | image | volume] ...


```

 __Parameters__

* `` Volume to adjust the range
* `` Set of projections of this volume
* `` Output adjusted volume (by default, the input one)
* `` Optimize the linear transformation. By default, keep the initially computed
* ` -probb_eval [p`0.2] = The goal function is evaluated each time from a random set of projections. Each image has a probability of p of being evaluated


### Examples and notes

Adjust a volume to a set of images


```

$ adjust_volume_grey_levels -i input_volume.vol -o output_volume.vol -sel experimental.sel


```

--[[Main.AlfredoSolano]] - 31 Jan 2007
# !xmipp_adjust_volume_grey_levels (xmipp version 3.0)


## Usage

Search for a linear transformation of the gray values of a volume so that the error between the theoretically projected images and the experimental images is minimized. This program must be used before computing the Volumetric SSNR the reconstruction algorithm scales the output volume differently.

__Parameters__

$``:            Volume to adjust its range.     $``:            Set of projections of the volume.     $`-o, --output &lt;volume_file`&gt;     $``:            Optimize the linear transformation. By default, keep the initially computed.     $`--probb_eval &lt;p`0.2&gt;

_Common options_    $`-v, --verbose &lt;verbose_level`1&gt;     $`-h, --help &lt;param`&gt;     $``:            Show a GUI to launch the program.     $``:            Show additional options.
## Examples

Adjust a volume to a set of images:<pre>   xmipp_adjust_volume_grey_levels -i input_volume.vol -m experimental.sel -o output_volume.vol</pre>
## User's comments


