

## New tree proposal

Rules:

* all in lowercase
* separation by underscores



[REPOSITORY]

* branches/
* tags/
* trunk/xmipp/
  * applications/
    * scripts/
      * backwards/ _(old programs names' wrappers)_
        * xmipp_adjust_volume
        * xmipp_align3D
        * xmipp_ang_distribution
        * ...
      * selfile_create/
      * mlf_align_2d/
      * mlf_refine3d/
      * mpi_mlf_align2d/
      * mpi_mlf_refine3d/
      * convert_pdb2descr/
      * convert_pdb2surface/
      * extract_sidechain_from_pdb/
      * protocols/
        * protocol_gui.py
        * protocol_kerdensom.py
        * protocol_ml_align2d.py _(respect names criteria!!)_
        * ...
    * legacy/ _(old xmipp code)_
      * find_center/
      * make_spectra/
    * programs/ _(a program is a piece of executable code)_
      * adjust_volume_grey_level/
      * align_tilt_pairs/
      * align_volumes/
      * ...
  * build/ _(SCons stuff, ignore...)_
  * installation/ _(maybe for an easier distribution)_
    * bin/
      * xmipp_adjust_volume_grey_level
      * xmipp_align_tilt_pairs
      * xmipp_align_volumes
      * ...
    * lib/
      * libINRIA.so
      * libXmippLegacy.so
      * libXmippClassification.so
      * libXmippData.so
      * ...
  * libraries/ _(still don't like this...)_
    * classification/
      * [all sources and headers together]
    * legacy/
    * reconstruction/
    * data/
    * graphics/
    * interface/
  * m4/
  * external/
    * INRIA/
      * sources/
    * Bilib/
      * headers/
      * sources/
      * types/
  * scons/
    * scons-local-0.XX.xx/
    * tools/



-- [[Main.AlfredoSolano]] - 02 Apr 2007
