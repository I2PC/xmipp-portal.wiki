

## Sourceforge release system:

 __Tag__

Create a new tag in subversion

<pre>
$ svn copy [https://newxmipp.svn.sourceforge.net/svnroot/newxmipp/trunk](https://newxmipp.svn.sourceforge.net/svnroot/newxmipp/trunk) \
 [https://newxmipp.svn.sourceforge.net/svnroot/newxmipp/tags/release-](https://newxmipp.svn.sourceforge.net/svnroot/newxmipp/tags/release-) -m"Release "
</pre>

Note that to download this release, you can use:<pre>
svn co https://newxmipp.svn.sourceforge.net/svnroot/newxmipp/tags/release-/xmipp
</pre>

 __Names__



* To be able to generate names automatically on the Download web page, call all files as follows (RELEASE is the release name)
  * sources:`Xmipp--src.tar.gz`
  * 32-bit linux:`Xmipp--i386.tar.gz`
  * 64-bit linux:`Xmipp--x86.tar.gz`



__Sources__



* Move the`xmipp/` directory to a meaningful name for this release: <pre>

mv xmipp Xmipp--src    </pre>

* Create a gzipped`tar` file of a fresh copy of the repository <pre>

tar zcf Xmipp--src    </pre>

__Binaries__



* We use the following machines to generate the binaries:
  * i386: rafa@planck (SuSe 9.3)
  * x64: roberto@clark (Debian XX)



For each platform(i386, x64...):



* Compile with all enabled except MPI (example in rafa@planck,[[SuSE]] 9.3) <pre>

$ cd Xmipp--src $ ./scons.configure  $ ./scons.compile    </pre>



* Copy`bin`,`lib` and`protocols` to an appropiate place: <pre>

$ cd .. $ mkdir Xmipp--i386/    </pre>



* Add the`README` file: <verbatim>

This is a binary release of Xmipp  (i386). It should work in most linux distributions. The following have been tested:

-[[SuSE]] 9.3 - openSuSE 11.1

More information of the package available at: xmipp.cnb.csic.es

Contents: - README - bin folder - lib folder - protocols folder

Install: - copy all folders to a convenient place - change to that directory - adjust the path for binaries and shared libraries:

Type "echo $SHELL" if you don't know which shell your machine has

* for BASH         export PATH=$PWD/bin:$PATH         export LD_LIBRARY_PATH=$PWD/lib:$LD_LIBRARY_PATH

* for TCSH         setenv PATH $PWD/bin:$PATH         setenv LD_LIBRARY_PATH $PWD/lib:$LD_LIBRARY_PATH

Note for non Debian/Ubuntu users:

Debian and derivatives have renumbered the TIFF shared library because of incompatibilities introduced around version 3.6.1. You may get the following error:

libtiff.so.4: cannot open shared object file: No such file or directory

A local fix is (run from Xmipp top directory):

$ ln -s /usr/lib/libtiff.so.3 ./lib/libtiff.so.4

The same may be necessary for libjpeg.so.6:

$ ln -s /usr/lib/libjpeg.so ./lib/libjpeg.so.6

If somehow it does not work please contact xmipp@cnb.csic.es or build Xmipp from sources    </verbatim>



* Create a gzipped`tar` file: <pre>

$ tar zcf Xmipp--i386/    </pre>

__Both__

* Upload the files to xmipp.cnb.csic.es (user=xmipp):<pre>
$ sftp Xmipp--src.tar.gz user@xmipp.cnb.csic.es:public_html/Downloads/.
</pre>



* Login to xmipp.cnb.csic.es (user=xmipp), and add this version to the option list of versions <verbatim>

$ ssh -X user@xmipp.cnb.csic.es $ cd public_html/Downloads $ nedit index.php    </verbatim>

__NOTES__:



* [[SuSE]] 9.3 still uses libstdc++.so.5, so g++-3.3 must be used (3.4+ uses v6 instead).



--[[Main.AlfredoSolano]] - 29 Nov 2007
