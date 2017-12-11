

## xray_import


### Purpose

This program converts a single-axis tilt series coming from a X-ray microscope in SPE format into a MRC stack. Several corrections are applied during this conversion including correction by the beam current, the exposure time, and the slitwidth. The flatfield and a possible darkfield are also corrected. The exact formula applied is


```

                                          (I-darkfield)/(expTime*beamCurrent*slitWidth)
   Icorrected=log10 ----------------------------------------------------------------------------
                                Avg{(Iflatfield-darkfield)/(expTime*beamCurrent*slitWidth)}


```

If the darkfield is not available, it is not used for the correction. The flatfields and the the tilt series may be in any directory. If the darkfield are available, they must be within the flatfield and the tilt series under a directory named darkfields (in small letters). For each SPE file there must be a positions file. For instance, the file myfile.spe must have in the same directory the file myfile-positions.txt. The exposure time, the beam current and the slit width are taken from this file.

The exposure time is the parameter xm:ccd:exp_time, the beam current is sr:current, and the slit width is xm:mono:slitwidth. The tilt angle xm:sample:rx.
### Usage


```

$ xray_import


```

 __Parameters__

* `` If darkfields are to be used for the tilt series, they must be within this directory under a directory named darkfields.
* `` The following files are created:
  * =rootname_darkfield.xmp: darkfield for the tilt series
  * =rootname_flatfields_darkfield.xmp: darkfield of the flatfields
  * =rootname_flatfields_avg.xmp: average flatfield corrected by its darkfield
  * =rootname.mrcs: MRC stack with tilt series fully corrected as described above
  * =rootname.sel:selfile with the images in the stack
  * =rootname.tlt:list of angles





* `` If no flatfield is provided, this correction is not applied.  If darkfields are to be used for the flatfields, they must be within this directory under a directory named darkfields.
* ` -crop [N`0] = Number of pixels to crop from each side. This is used to avoid some black pixels of some cameras
* ` -thr [N`1] = Number of threads available for the conversion


### Examples and notes

The most standard call is


```

$ xray_import -data 10s -flat flatfields -oroot ProcessedData/img -crop 7


```

--[[Main.CoSS]] - 17 Sep 2010
