

# !xmipp_apropos (v3.1)


## Usage

Search for Xmipp programs that are related to some keywords.    Useful for when does not remember a program name.

 __Parameters__

$``:            Keyword list to search programs matching      $ or``:            Update the database with programs info      $ or``:            List all Xmipp programs or categories      $`-t, --type &lt;type`programs&gt;        where &lt;type&gt; can be:

* 
  * 
  * 
  * 
  * 


## Examples and notes

Search for program containing the keyword 'header'<pre>
   xmipp_apropos -i header
</pre>Search for program containing the keywords 'noise' and 'gaussian'<pre>
   xmipp_apropos noise gaussian
</pre>List all xmipp programs<pre>
   xmipp_apropos --list
</pre>List all xmipp metadata labels<pre>
   xmipp_apropos --list -t labels
</pre>
## User's comments


