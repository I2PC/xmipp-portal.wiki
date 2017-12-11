
<table>
  <tr>
    <td>
      Full Name:
    </td>
    <td>
      <input type="text" name="FullName" value="" size="40" onblur="this.form.topic.value = wikify(this.value);"  />
    </td>
  </tr>
  <tr>
    <td>
      Check if you want to subscribe to Xmipp3.0 user mail list:
    </td>
    <td>
      <checkbox name="RegisterMaillist"><input type="checkbox"/></input></checkbox>
    </td>
  </tr>
  <tr>
    <td>
      Organization of Procedence:
    </td>
    <td>
      <input type="text" name="OrganizationProcedence" value="" size="40" onblur="this.form.topic.value = wikify(this.value);"/>
    </td>
  </tr>
</table>
<script type="text/javascript"> <!-- Hide [[JavaScript]] and \x{fffd}pre0\x{fffd} escaping TWiki rendering --></script> <form name="new" action=" </select> |

<table>
  <tr>
    <td>
      Xmipp Version:
    </td>
    <td>
      <select name="XmippVersion"> <option></option> %SEARCH{ "^\
    </td>
    <td>
       __.__ *\
    </td>
    <td>
      " type="regex" topic="XmippVersion" multiple="on" nonoise="on" format="<option>$pattern(^\
    </td>
    <td>
      (.*?) \
    </td>
    <td>
      .*)</option>" }% </select>
    </td>
  </tr>
  <tr>
    <td>
      OS:
    </td>
    <td>
      <select name="OsType"> <option></option> %SEARCH{ "^\
    </td>
    <td>
       __.__ *\
    </td>
    <td>
      " type="regex" topic="OsType" multiple="on" nonoise="on" format="<option>$pattern(^\
    </td>
    <td>
       __(.__?) *\
    </td>
    <td>
      .*)</option>" }% </select>
    </td>
  </tr>
  <tr>
    <td>
      Plattform Architecture:
    </td>
    <td>
      <select name="PlattformArchitecture"> <option></option> %SEARCH{ "^\
    </td>
    <td>
       __.__ *\
    </td>
    <td>
      " type="regex" topic="PlattformArchitecture" multiple="on" nonoise="on" format="<option>$pattern(^\
    </td>
    <td>
       __(.__?) *\
    </td>
    <td>
      .*)</option>" }% </select>
    </td>
  </tr>
  <tr>
    <td>
      
    </td>
    <td>
      <input type="submit" class="twikiSubmit" value="Proceed with download" />
    </td>
  </tr>
</table>
<input type="hidden" name="topicparent" value="DownloadXmippApp" /> <input type="hidden" name="templatetopic" value="DownloadTemplate" /> <input type="hidden" name="onlynewtopic" value="on" /> <input type="hidden" name="onlywikiname" value="on" /> </form>

-- [[Main.IgnacioFoche]] - 2012-05-18
