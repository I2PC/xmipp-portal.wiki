

# !xmipp_phantom_simulate_microscope (v3.0)


## Usage

Simulate the effect of the microscope on ideal projections.

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;



_CTF options_    $``:            a CTF description, if this param is not supplied it should come in metadata      $``:            apply noise after CTF      $`--defocus_change &lt;v`0&gt;

_Noise options_    $`--noise &lt;stddev&gt; &lt;w`0.5&gt;     $ or``:            the necessary noise power for a specified SNR is estimated      $ or``:            do not add any noise, only simulate the CTF
## Examples and notes

Generate a set of images with the CTF applied without any noise<pre>
   xmipp_phantom_simulate_microscope -i g0ta.sel --oroot g1ta --ctf untilt_ARMAavg.ctfparam
</pre>Generate a set of images with a target SNR<pre>
   xmipp_phantom_simulate_microscope -i g0ta.sel --oroot g2ta --ctf untilt_ARMAavg.ctfparam --targetSNR 0.2 --after_ctf_noise
</pre>Generate a set of images with the CTF applied and noise before and after CTF<pre>
   xmipp_phantom_simulate_microscope -i g0ta.sel --oroot g2ta --ctf untilt_ARMAavg.ctfparam --noise 4.15773 --after_ctf_noise
</pre>
## User's comments


