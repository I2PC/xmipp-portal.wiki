

## psd_enhance
### Purpose

This utility allows you to enhance the visibility of diffraction (Thon) rings in a power specrum density (PSD) image and in selfiles with PSD images.  The PSD images are computed by xmipp_assign_CTF or xmipp_adjust_CTF
### Usage


```

$ psd_enhance -i ...


```

 __Parameters__

* ``
* `` If no output file is given, then the input one is rewritten





* ``
* ``__OR__`` If no output extension neither root are given, then the input ones are rewritten
* `` Do not produce on screen information





* `` By default, it is assumed that the image must be centered. Use this option if you want to disable the centering
* `` By default, it is assumed that log10 must be applied on the image. Use this option if you want to disable the logarithm function
* ` -f1 [freq_low`0.05] = Low cut-off frequency for band-pass filtration (between 0 and 0.5)
* ` -f2 [freq_high`0.2] = High cut-off frequency for band-pass filtration (between 0 and 0.5)
* ` -decay [freq_decay`0.02] = Decay for the transition bands (between 0 and 0.5)
* ` -m1 [freq_low`0.025] = Inner radius for the annular mask in the frequency domain (between 0 and 0.5)
* ` -m2 [freq_high`0.2] = Outer radius for the annular mask in the frequency domain (between 0 and 0.5)


### Examples and notes.

To enhance a single PSD use


```

$ psd_enhance -i this_psd.psd -o this_psd_enhanced.epsd
$ show -psd this_psd.psd &
$ show -img this_psd_enhanced.psd &


```

The results are:

<table>
  <tr>
    <td>
      /this_psd.jpg
    </td>
    <td>
      /this_psd_enhanced.jpg
    </td>
  </tr>
</table>
Enhancing of a single PSD image using the default values of the filter and mask parameters. The input images are overwritten.


```

$ psd_enhance -i g0ta00001.psd 


```

Enhancing of a sel file using the default values of the filter and mask parameters. A new extension is given to output images, ie, if input images are of the like of`g0ta0001.psd`, then the output ones will be`g0ta0001.enh`.


```

$ psd_enhance -i g0ta.sel -oext enh


```

Enhancing of a single PSD image using the band-pass filter with the lower cut-off frequency of 0.03 and the annular mask with the the outer radius of 0.4. The default values for all remaining parameters are used and the result is written in a new image.


```

$ psd_enhance -i g0ta00001.psd -o g0ta00001.enh -f1 0.03 -m2 0.4


```

Enhancing of a single PSD image computed in SPIDER (the SPIDER power specta images should not be centered). The default values for the filter and mask parameters are used and the result is written in a new image.


```

$ psd_enhance -i g0ta00001.spi -o g0ta00001.enh -dont_center 


```

--[[Main.AlfredoSolano]] - 17 Jan 2007


