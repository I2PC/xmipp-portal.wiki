

# !xmipp_reconstruct_fourier (v3.1)


## Usage

Generate 3D reconstructions from projections using direct Fourier interpolation with arbitrary geometry.    Kaisser-windows are used for interpolation in Fourier space.

 __Parameters__

$``:            Metadata file with input projections      $`-o &lt;volume_file`rec_fourier.vol&gt;     $`--iter &lt;iterations`1&gt;     $`--sym &lt;symfile`c1&gt;     $`--padding &lt;proj`2.0&gt; &lt;vol=2.0&gt;     $``:            Filename root for FSC files      $`--max_resolution &lt;p`0.5&gt;     $``:            Use weights stored in the image metadata      $`--thr &lt;threads`1&gt; &lt;rows=1&gt;     $`--blob &lt;radius`1.9&gt; &lt;order=0&gt; &lt;alpha=15&gt;
## Examples and notes

For reconstruct enforcing i3 symmetry and using stored weights:<pre>
   xmipp_reconstruct_fourier  -i reconstruction.sel --sym i3 --weight
</pre>
## User's comments


