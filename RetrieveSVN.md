
 ["expect"](http://expect.nist.gov/) is required. (expect is available in all major distribution)


```

#!/usr/bin/expect

set SVN svn

set USER <your_sourceforge_user>
set PASSWORD "<your_sourceforge_passwd>\r"

# shouldn't need to modify anything below this point


eval spawn $CVS  $argv
expect "password:"
send "$PASSWORD"
interact


```

If the script file is called cvs.sh then

<pre>
   svn.sh submmit -m "my_comment" program_name.cc
</pre>

will submmit the file _program_name.cc_ to the repository with the comment _my_comment_


