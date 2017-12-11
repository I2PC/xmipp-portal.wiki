

# !xmipp_import_ctfdat (v3.1)


## Usage

Import a ctfparam file from Xmipp2.4 version    The old style ctfparam file is converted to a new    metadata file and each ctfparam is also converted    Two files will be generated:     $oroot.ctfdat with new ctfdata    $oroot.ctfparam with all ctfparam in different blocks    New Xmipp3.0 CTF definition can be found: [http://i2pc.cnb.csic.es/emx/CargarDictionaryFormat.htm?type=Convention#ctf](http://i2pc.cnb.csic.es/emx/CargarDictionaryFormat.htm?type=Convention#ctf)

 __Parameters__

$``:            Old Xmipp2.4 CTF list file (.ctfdat)      $``:            Output files prefix
## Examples and notes

<pre>
   xmipp_import_ctfparam -i old.ctfparam -o new.ctfparam
</pre>
## User's comments


