

# !xmipp_metadata_utilities (v3.1)


## Usage

Perform several operations on metadata files.    If the -o option is not used the original metadata will be modified.     Also you can use the --print option just to print out the result metadata to screen.     The combination of -i and -o without other operations can serve to extract data blocks     inside a medata and write to an independent one.

 __See also__ [[Metadata_import_v3]]

 __Parameters__

$``:            Input metadata file      $``:            Output metadata file, if not provided result will overwrite input file      $`--set, -s &lt;set_operation&gt; &lt;md2_file&gt; &lt;label`image&gt; &lt;label2=image2&gt;        where &lt;set_operation&gt; can be:

* 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  *  $ or``:            Operations on the metadata structure   where &lt;operation&gt; can be:
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  * 
  *  $ or``:            File operations   where &lt;file_operation&gt; can be:
  * 
  * 
  * 
  *  $ or``:            Query operations   where &lt;query_operation&gt; can be:
  * 
  * 
  * 
  * 
  * 
  *  $ or``:            Fill a column values(should be of same type)   where &lt;fill_mode&gt; can be:
  * 
  * 
  * 
  * 
  * 
  *  $``:            Just print medata to stdout, or if -o is specified written to disk.   this option is useful for extrating data blocks inside a metadata.   $`--mode &lt;mode`overwrite&gt;  where &lt;mode&gt; can be:
  * 
  * 


## Examples and notes

Concatenate two metadatas. If label is not provided, by default is 'image'<pre>
   xmipp_metadata_utilities -i mD1.doc --set union mD2.doc  -o out.doc
</pre>Intersect two metadatas using label 'order_'<pre>
   xmipp_metadata_utilities -i mD1.doc --set intersection mD2.doc order_ -o out.doc
</pre>Combine columns from two metadatas. Be sure of both have same number of rows and also  there aren't common columns, in that case second metadata columns will be used<pre>
   xmipp_metadata_utilities -i mD1.doc --set merge mD2.doc -o out.doc
</pre>Sort the elements in metadata (using default label 'image').<pre>
   xmipp_metadata_utilities -i mD1.doc -s sort -o out.doc
</pre>You can also add columns and 'filling' its values with different options By example, to add the column 'shiftX' with uniform random value between 0 and 10<pre>
   xmipp_metadata_utilities -i mD1.doc --fill shiftX rand_uniform 0 10 -o out.doc
</pre>Or for initialize metadata columns 'shiftX' and 'shiftY' with a constant value of 5<pre>
   xmipp_metadata_utilities -i mD1.doc -l "shiftX shiftY" constant 5 -o out.doc
</pre>If you have columns that represent the filename of a metadata with other data (ex CTFParams) you cant 'expand' the column with the values in that metadta<pre>
   xmipp_metadata_utilities -i mD1.doc --fill CTFParams expand -o outExpanded.doc
</pre>For check all options availables for 'filling' mode, use:<pre>
   xmipp_metadata_utilities --help fill
</pre>write metadata as table in Sqlite3 database. (use xmipp_sqlite3 to visualize results)<pre>
   xmipp_metadata_utilities -i blocknameIn@mD1.doc -o blocknameOut@mD1.sqlite
</pre>write metadata as xml file.<pre>
   xmipp_metadata_utilities -i blocknameIn@mD1.doc -o blocknameOut@mD1.xml
</pre>Copy files in metadata to a location. The metadata will be also copied to new location<pre>
   xmipp_metadata_utilities -i mD1.doc --file copy /home/pepe/newLocation
</pre>Delete files in metadata.<pre>
   xmipp_metadata_utilities -i mD1.doc --file delete
</pre>Select elements in metadata that satisfy a given constrain.<pre>
   xmipp_metadata_utilities -i mD1.doc --query select "angleRot > 10 AND anglePsi < 0.5" -o out.doc
</pre>You can also modify your data using SQLite syntax expression<pre>
  xmipp_metadata_utilities  -i a.doc --operate modify_values "angleRot=2.*angleRot" -o b.doc
  xmipp_metadata_utilities  -i a.doc --operate modify_values "angleRot=radians(angleRot)" -o b.doc
  xmipp_metadata_utilities  -i a.doc --operate modify_values "angleRot=sin(radians(angleRot))" -o b.doc
  xmipp_metadata_utilities  -i a.doc --operate modify_values "angleRot=sqrt(angleRot)" -o b.doc
  xmipp_metadata_utilities  -i a.doc --operate modify_values "image=replace(image, 'xmp','spi')" -o b.doc
  xmipp_metadata_utilities  -i a.doc --operate modify_values "image='new_prefix_dir/'||image" -o b.doc
</pre>Count number of images per CTF<pre>
   xmipp_metadata_utilities -i mD1.doc -q count CTFModel -o out.doc
</pre>images asigned a ctfgroup<pre>
   xmipp_metadata_utilities -i mD1.doc -q sum defocusGroup count -o out.doc
</pre>Print the metadata Size<pre>
   xmipp_metadata_utilities -i mD1.doc --query size
</pre>Rename Column<pre>
   xmipp_metadata_utilities -i mD1.doc --operate rename_column "weight wRobust"
</pre>
## User's comments


