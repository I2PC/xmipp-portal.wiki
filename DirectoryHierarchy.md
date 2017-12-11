

# Protocols Directory Hierarchy

The top level directory (named $ProjectDir in the scripts) is user defined, and all data will be created in or below this directory. Each protocol will create its own subdirectory (see the suggested names below). Inside these subdirectories, each protocol will create a subsubdirectories for each execution of the corresponding protocol (with user defined names, like run1, test2, etc.). These subsubdirectories are called working directories.

<table>
  <tr>
  <th>
protocol name  </th>
  <th>
subdirectory name  </th>
  </tr>
  <tr>
    <td>
      Preprocess micrographs
    </td>
    <td>
      Preprocessing
    </td>
  </tr>
  <tr>
    <td>
      Manual particle selection
    </td>
    <td>
      Preprocessing
    </td>
  </tr>
  <tr>
    <td>
      Preprocess particles
    </td>
    <td>
      Preprocessing
    </td>
  </tr>
  <tr>
    <td>
       [[ML2D]] classification
    </td>
    <td>
      ML2D
    </td>
  </tr>
  <tr>
    <td>
      kerdenSOM classification
    </td>
    <td>
      SOM
    </td>
  </tr>
  <tr>
    <td>
      Rotational spectra classification
    </td>
    <td>
      RotSpectra
    </td>
  </tr>
  <tr>
    <td>
      Random conical tilt
    </td>
    <td>
      RCT
    </td>
  </tr>
  <tr>
    <td>
       [[ML3D]] classification
    </td>
    <td>
       [[ML3D]]
    </td>
  </tr>
  <tr>
    <td>
      Projection matching refinement
    </td>
    <td>
      ProjMatch
    </td>
  </tr>
  <tr>
    <td>
      Multi-resolution refinement
    </td>
    <td>
      HighRes3D
    </td>
  </tr>
  <tr>
    <td>
      Logging and accountting
    </td>
    <td>
      Logs
    </td>
  </tr>
</table>


-- [[Main.RobertoMarabini]] - 09 Oct 2007
