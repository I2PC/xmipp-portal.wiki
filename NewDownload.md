
 [Scipion](http://scipion.cnb.csic.es). We recommend that you [install Scipion](https://github.com/biocompwebs/scipion/wiki/How-to-Install) and run Xmipp inside it.

If you need to run old Xmipp versions, you can download them using the form below.

Please choose Xmipp flavour you want to install and fill in the required fields.

Note: we will not share your information with anyone! We use the number of downloads to justify our funding.

<table>
  <tr>
    <td>
      Full Name:
    </td>
    <td>
      <input type="text" name="FullName" value="" size="40" onblur="this.form.topic.value = wikify(this.value)+wikify(this.form.OrganizationProcedence.value)+this.form.servertime.value;"   />
    </td>
  </tr>
  <tr>
    <td>
      E-mail:
    </td>
    <td>
      <input type="text" name="EmailContact" value="" size="40"   />
    </td>
  </tr>
  <tr>
    <td>
      Subscribe to user mail list?:
    </td>
    <td>
      <select name="RegisterMaillist"> %SEARCH{ "\
    </td>
    <td>
       [[RegisterMaillist]].*select" type="regex" topic="DownloadForm" multiple="on" nonoise="on" format=">>$percntCALC{$LISTJOIN($sp, $LISTMAP(<option>$item</option> , $TRIM($pattern(.*?select[^\
    </td>
    <td>
      ]*\
    </td>
    <td>
      [^\
    </td>
    <td>
      ]*\
    </td>
    <td>
      [ ,]*([^\
    </td>
    <td>
      ]*).*))))}$percnt<<" }% </select>
    </td>
  </tr>
  <tr>
    <td>
      Organization of Procedence:
    </td>
    <td>
      <input type="text" name="OrganizationProcedence" value="" size="40" onblur="this.form.topic.value = wikify(this.form.FullName.value)+wikify(this.value)+this.form.servertime.value;"/>
    </td>
  </tr>
  <tr>
    <td>
      Country of Procedence:
    </td>
    <td>
      <select name="CountryProcedence"> %SEARCH{ "\
    </td>
    <td>
       [[CountryProcedence]].*select" type="regex" topic="DownloadForm" multiple="on" nonoise="on" format=">>$percntCALC{$LISTJOIN($sp, $LISTMAP(<option>$item</option> , $TRIM($pattern(.*?select[^\
    </td>
    <td>
      ]*\
    </td>
    <td>
      [^\
    </td>
    <td>
      ]*\
    </td>
    <td>
      [ ,]*([^\
    </td>
    <td>
      ]*).*))))}$percnt<<" }% </select>
    </td>
  </tr>
  <tr>
    <td>
      Xmipp Version:
    </td>
    <td>
      <select name="XmippVersion"> %SEARCH{ "\
    </td>
    <td>
       [[XmippVersion]].*select" type="regex" topic="DownloadForm" multiple="on" nonoise="on" format=">>$percntCALC{$LISTJOIN($sp, $LISTMAP(<option>$item</option> , $TRIM($pattern(.*?select[^\
    </td>
    <td>
      ]*\
    </td>
    <td>
      [^\
    </td>
    <td>
      ]*\
    </td>
    <td>
      [ ,]*([^\
    </td>
    <td>
      ]*).*))))}$percnt<<" }% </select>
    </td>
  </tr>
  <tr>
    <td>
      OS:
    </td>
    <td>
      <select name="OsType"> %SEARCH{ "\
    </td>
    <td>
       [[OsType]].*select" type="regex" topic="DownloadForm" multiple="on" nonoise="on" format=">>$percntCALC{$LISTJOIN($sp, $LISTMAP(<option>$item</option> , $TRIM($pattern(.*?select[^\
    </td>
    <td>
      ]*\
    </td>
    <td>
      [^\
    </td>
    <td>
      ]*\
    </td>
    <td>
      [ ,]*([^\
    </td>
    <td>
      ]*).*))))}$percnt<<" }% </select>
    </td>
  </tr>
  <tr>
    <td>
      Plattform Architecture:
    </td>
    <td>
      <select name="PlattformArchitecture"> %SEARCH{ "\
    </td>
    <td>
       [[PlattformArchitecture]].*select" type="regex" topic="DownloadForm" multiple="on" nonoise="on" format=">>$percntCALC{$LISTJOIN($sp, $LISTMAP(<option>$item</option> , $TRIM($pattern(.*?select[^\
    </td>
    <td>
      ]*\
    </td>
    <td>
      [^\
    </td>
    <td>
      ]*\
    </td>
    <td>
      [ ,]*([^\
    </td>
    <td>
      ]*).*))))}$percnt<<" }% </select>
    </td>
  </tr>
</table>
<!--  <script type="text/javascript"> --> <!-- Hide [[JavaScript]] and \x{fffd}pre0\x{fffd} escaping TWiki rendering --> <!-- </script> <form name="new" action="/" method="post">

<input type="hidden" name="topicparent" value="DownloadsDB" /> <input type="hidden" name="templatetopic" value="DownloadTemplate" /> <input type="hidden" name="onlynewtopic" value="on" /> <input type="hidden" name="onlywikiname" value="on" /> <input type="hidden" name="topic" value="" size="40" /> <input type="hidden" name="servertime" value=" -->





If you need any help you may contact us on

If you want to now whether exists a build or source package newer than the one you already donwloaded, look at the following package build info:

 __ *3.1 version__:

* Source code -  (GMT+1)
* Linux binaries (Deb distros - Ubuntu built):
  * 64 bits arch (x86_64) -  (GMT+1)
* Linux binaries (Rpm distros -CentOS built):
  * 64 bits arch (x86_64) -  (GMT+1)
* Linux binaries (!OpenSuSE built):
  * 64 bits arch (x86_64) -  (GMT+1)
* Linux binaries (!CentOS5 built):
  * 64 bits arch (x86_64) -  (GMT+1)
* MAC OS X (10.8):
  * 64 bits arch (x86_64) -  (GMT+1)

 __ *Development version__:

* Source code -  (GMT+1)
* Linux binaries (generic):
  * 32 bits arch (i386) -  (GMT+1)
  * 64 bits arch (x86_64) -  (GMT+1)
* Linux binaries (!CentOS):
  * 32 bits arch (i386) -  (GMT+1)
  * 64 bits arch (x86_64) -  (GMT+1)



View the [[DownloadStatistics]]
