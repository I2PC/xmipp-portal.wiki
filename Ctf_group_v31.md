

# !xmipp_ctf_group (v3.1)


## Usage

Generate CTF (or defocus) groups from a single CTFdat file.    The automated mode groups all images with absolute difference in    CTF-values up to a given resolution below a given threshold.    For example the example bellow groups all images together with    absolute CTF differences smaller than 0.5 up to 15 Angstroms resolution).    A complementary manual mode allows to combine different groups or to split)    groups up even further.

 __See also__ [[Ctf_create_ctfdat_v3]]

 __Parameters__

$``:            Input CTFdat file for all data      $`-o &lt;oext`ctf:stk&gt;     $`--pad &lt;float`1&gt;     $``:            Output filters for phase-flipped data      $``:            Exclude anisotropic CTFs from groups      $``:            Also calculate Wiener filters      $``:            This sampling rate overwrites the one in the ctf.param files      $`--memory &lt;double`1.&gt;     $``:            Compute Groups using 1D CTF, select this option is you have many                   non astismatic CTFs      $`--wc &lt;float`-1&gt;

_MODE 1: AUTOMATED:_    $`--error &lt;float`0.5&gt;     $`--resol &lt;float`-1&gt;

_MODE 2: MANUAL:_    $``:            1-column docfile with defocus values where to split the data
## Examples and notes

Example of use: Sample using automated mode (resolution = 15 Ang.)<pre>
   xmipp_ctf_group --ctfdat all_images_new.ctfdat -o[[CtfGroupsNew]]/ctfAuto   --wiener --wc -1 --pad 2 --phase_flipped --error 0.5 --resol 15
</pre>Example of use: Sample using manual mode (after manual editing of ctf_group_split.doc)<pre>
   xmipp_ctf_group --ctfdat all_images_new.ctfdat -o[[CtfGroupsNew]]/ctfManual --wiener --wc -1 --pad 2 --phase_flipped --split[[CtfGroupsNew]]/ctf_group_split.doc
</pre>
## User's comments


