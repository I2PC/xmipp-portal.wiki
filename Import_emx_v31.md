

# !xmipp_import_emx (v3.0)


## Usage

Convert  from EMX metadata files

 __Parameters__

$``:            Input metadata file       $`--mode, -m &lt;mode`micCTF&gt;        where &lt;mode&gt; can be:

* 
  * 
  * 
  *  $``:            do not validate xml against schema   validation may require net connection   and program xmllint installed   $``:            do not import   $`--schema, -s &lt;schema`default&gt;  $`--oroot &lt;outputdir`.&gt;


## Examples and notes

<pre>
 default= http://sourceforge.net/p/emexchange/code/ci/master/tree/trunk/resourcesEmx/schemas/emx.xsd?format=raw>
</pre>Import information from EMX file to Xmipp<pre>
xmipp_import_emx -i particlePicking.emx -m micCTF 
</pre>
## User's comments



--[[Main.CoSS]] - 2014-02-14
