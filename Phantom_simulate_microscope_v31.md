

# !xmipp_phantom_simulate_microscope (v3.1)


## Usage

Simulate the effect of the microscope on ideal projections.

 __Parameters__

$``:           Input file: metadata, stack, volume or image.      $`--mode &lt;mode`overwrite&gt;        where &lt;mode&gt; can be:

* 
  * 
  *  $`--label &lt;image_label`image&gt;  $`-o, --output &lt;output_file`&gt;  $`--oroot &lt;root`&gt;  $`--save_metadata_stack &lt;output_md`&gt;  $``:            Store the original image filename in the output    metadata in column imageOriginal.   $``:            Preserve the columns from the input metadata.   Some of the column values can be changed by the program.



_CTF options_    $`--ctf &lt;CTFdescr`&gt;     $``:            apply noise after CTF      $`--defocus_change &lt;v`0&gt;

_Noise options_    $`--noise &lt;stddev&gt; &lt;w`0.5&gt;     $ or``:            the necessary noise power for a specified SNR is estimated      $ or``:            do not add any noise, only simulate the CTF      $`--downsampling &lt;D`1&gt;
## Examples and notes

Generate a set of images with the CTF applied without any noise<pre>
   xmipp_phantom_simulate_microscope -i g0ta.sel --oroot g1ta --ctf untilt_ARMAavg.ctfparam
</pre>Generate a set of images with a target SNR<pre>
   xmipp_phantom_simulate_microscope -i g0ta.sel --oroot g2ta --ctf untilt_ARMAavg.ctfparam --targetSNR 0.2 --after_ctf_noise
</pre>Generate a set of images with the CTF applied and noise before and after CTF<pre>
   xmipp_phantom_simulate_microscope -i g0ta.sel --oroot g2ta --ctf untilt_ARMAavg.ctfparam --noise 4.15773 --after_ctf_noise
</pre>
## User's comments


