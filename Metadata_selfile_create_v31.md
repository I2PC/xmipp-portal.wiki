

# !xmipp_metadata_selfile_create (v3.1)


## Usage

Create a metadata from a file pattern.

 __Parameters__

$``:            Pattern to match      $``:            Output metadata      $`-l &lt;label`image&gt;     $``:            Check if the images are stacks
## Examples and notes

<pre>
   xmipp_metadata_selfile_create -p "Images/*xmp" -o all_images.sel -isstack
</pre>
## User's comments


