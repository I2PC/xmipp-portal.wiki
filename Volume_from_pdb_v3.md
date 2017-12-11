

# !xmipp_volume_from_pdb (v3.0)


## Usage

Covert a PDB file to a volume.

 __Parameters__

$``:            File to process      $``:            Root name for output      $`--sampling &lt;Ts`1&gt;     $`--high_sampling_rate &lt;highTs`0.08333333&gt;     $`--size &lt;output_dim`-1&gt;     $``:            Center PDB with the center of mass      $``:            Use blobs instead of scattering factors      $``:            Use a simple Gaussian adapted to each atom      $`--fixed_Gaussian &lt;std`-1&gt;     $`--intensityColumn &lt;intensity_type`occupancy&gt;        where &lt;intensity_type&gt; can be:

* 
  * 
  * 


## Examples and notes

Sample at 1.6A and limit the frequency to 10A<pre>
   xmipp_volume_from_pdb -i 1o7d.pdb --sampling 1.6
   xmipp_transform_filter -i 1o7d.vol -o 1o7dFiltered.vol --fourier low_pass 10 raised_cosine 0.05 --sampling 1.6
</pre>
## User's comments


