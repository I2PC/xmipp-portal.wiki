

# !xmipp_ctf_correct_wiener3d (v3.1)


## Usage

Wiener filtering of volumes    The program combines a set of volumes, each one with its one CTF and produces a deconvolved Wiener volume

 __Parameters__

$``:            Metadata with the volumes, ctfs, number of images in that group  The metadata labels are_image, _CTFModel, _class_count      $``:            Output rootname   oroot+_deconvolved.vol contains the combination of all volumes  oroot+_ctffiltered_group01.vol contains each volume obtained after filtering the deconvolved one  With verbose==2: oroot+_wien01.txt contains the Wiener filters in Fourier      $`--minFreq &lt;Ang`-1&gt;     $``:            Use this if the maps were reconstructed from phase corrected images       $`--wienerConstant &lt;K`0.05&gt;
## Examples and notes

<pre>
xmipp_ctf_correct_wiener3d -i ctf_correct3d.xmd --oroot volumeCorrected
</pre> In the following link you can find an example of input file:

&nbsp;<a href="http://sourceforge.net/p/testxmipp/code/ci/master/tree/input/ctf_correct3d.xmd?format=raw">http://sourceforge.net/p/testxmipp/code/ci/master/tree/input/ctf_correct3d.xmd?format=raw</a>
## User's comments


