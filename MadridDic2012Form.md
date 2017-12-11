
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
</table>


<input type="hidden" name="topicparent" value="DownloadsDB" /> <input type="hidden" name="templatetopic" value="DownloadTemplate" /> <input type="hidden" name="onlynewtopic" value="on" /> <input type="hidden" name="onlywikiname" value="on" /> <input type="hidden" name="topic" value="" size="40" /> <input type="hidden" name="servertime" value=" -->




