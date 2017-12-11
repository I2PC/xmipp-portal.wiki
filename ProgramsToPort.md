

### Programs to port

To do:

* Port to [[XmippProgram]] ( check the use of tryRun instead of run)
* Update Wiki (--xmipp_write_wiki)
* Create test
* Submit test to repository



<table>
  <tr>
  <th>
Mode  </th>
  <th>
Oldp program name  </th>
  <th>
Programmer  </th>
  <th>
Status  </th>
  <th>
New program name, or program combination  </th>
  <th>
Updated [[WikiHelp]]  </th>
  <th>
Performance  </th>
  <th>
 [[TestProgram]]  </th>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/add_noise/add_noise_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      transform_add_noise
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/adjust_volume_grey_levels/adjust_volume_grey_levels_main.cpp
    </td>
    <td>
      Kino
    </td>
    <td>
      Done
    </td>
    <td>
      transform_adjust_volume_grey_levels_main.cpp
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      
    </td>
    <td>
      app/prog/align2d/align2d_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_image_align
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/align_tilt_pairs/align_tilt_pairs_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_image_align_tilt_pairs
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/align_volumes/align_volumes_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_volume_align
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/angular_align_dual_tilt_series/angular_align_dual_tilt_series_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_tomo_align_dual_tilt_series
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/angular_assign_for_tilt_series/angular_assign_for_tilt_series_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_tomo_align_tilt_series
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/angular_assign_for_tomogram/angular_assign_for_tomogram_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_tomo_align_refinement
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/angular_class_average/angular_class_average_main.cpp
    </td>
    <td>
      aerey
    </td>
    <td>
      Failure
    </td>
    <td>
      Moved to Unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      0
    </td>
    <td>
      app/prog/angular_commonline/angular_commonline_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/angular_continuous_assign/angular_continuous_assign_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      Done
    </td>
    <td>
      Done
    </td>
    <td>
      OK
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/angular_discrete_assign/angular_discrete_assign_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      Done
    </td>
    <td>
      Done
    </td>
    <td>
      OK
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/angular_distance/angular_distance_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      Done
    </td>
    <td>
      Done
    </td>
    <td>
      OK
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/angular_distribution_show/angular_distribution_show_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      Done
    </td>
    <td>
      Done
    </td>
    <td>
      Ok
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/angular_neighbourhood/angular_neighbourhood_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      Done
    </td>
    <td>
      Done
    </td>
    <td>
      Ok
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/angular_projection_matching/angular_projection_matching_main.cpp
    </td>
    <td>
      aerey
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      Done
    </td>
    <td>
      Done
    </td>
    <td>
      Ok
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/angular_project_library/angular_project_library_main.cpp
    </td>
    <td>
      aerey
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      Done
    </td>
    <td>
      Done
    </td>
    <td>
      Ok
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/angular_rotate/angular_rotate_main.cpp
    </td>
    <td>
      Kino
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      Done
    </td>
    <td>
      Done
    </td>
    <td>
      Ok
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/apropos/apropos_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      Done
    </td>
    <td>
      N.A.
    </td>
    <td>
      N.A.
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/average/average_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_image_statistics
    </td>
    <td>
      Done
    </td>
    <td>
      Done
    </td>
    <td>
      Ok
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/center_image/center_image_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      transform_center_image_main.cpp
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/classify_analyze_cluster/classify_analyze_cluster_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      Done
    </td>
    <td>
      Done
    </td>
    <td>
      Ok
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/classify_batch_som/classify_batch_som_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/classify_fcmeans/classify_fcmeans_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/classify_fkcn/classify_fkcn_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/classify_fsom/classify_fsom_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/classify_kcmeans/classify_kcmeans_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/classify_kerdensom/classify_kerdensom_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      Done
    </td>
    <td>
      Done
    </td>
    <td>
      Ok
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/classify_pca/classify_pca_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/classify_project_pca/classify_project_pca_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/classify_sammon_projection/classify_sammon_projection_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/classify_som/classify_som_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      0
    </td>
    <td>
      app/prog/common_lines/common_lines_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      0
    </td>
    <td>
      app/prog/convert_angle/convert_angle_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      
    </td>
    <td>
      app/prog/convert_data2descr/convert_data2descr_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/convert_data2img/convert_data2img_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_image_vectorize
    </td>
    <td>
      Done
    </td>
    <td>
      Done
    </td>
    <td>
      Ok
    </td>
  </tr>
  <tr>
    <td>
      0
    </td>
    <td>
      app/prog/convert_data2pdb/convert_data2pdb_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/convert_data2vol/convert_data2vol_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_image_vectorize
    </td>
    <td>
      Done
    </td>
    <td>
      Done
    </td>
    <td>
      Ok
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/convert_image/convert_image_main.cpp
    </td>
    <td>
      Kino
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_image_convert
    </td>
    <td>
      Done
    </td>
    <td>
      Done
    </td>
    <td>
      Ok
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/convert_img2data/convert_img2data_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_image_vectorize
    </td>
    <td>
      Done
    </td>
    <td>
      Done
    </td>
    <td>
      Ok
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/convert_pdb2vol/convert_pdb2vol_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_volume_from_pdb
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/convert_vol2data/convert_vol2data_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_image_vectorize
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/convert_vol2pseudo/convert_vol2pseudo_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_volume_to_pseudoatoms
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/convert_voxels22blobs/convert_voxels22blobs_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/correct_bfactor/correct_bfactor_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_volume_correct_bfactor
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/correlation/correlation_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/create_projection_library/create_projection_library_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      renamed as xmipp_angular_project_library
    </td>
    <td>
      Done
    </td>
    <td>
      Done
    </td>
    <td>
      Ok
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/ctf_correct_amplitude3d/ctf_correct_wiener3d_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      renamed as xmipp_ctf_correct_wiener3d
    </td>
    <td>
      Done
    </td>
    <td>
      Done
    </td>
    <td>
      Ok
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/ctf_correct_idr/ctf_correct_idr_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      Done
    </td>
    <td>
      Done
    </td>
    <td>
      Ok
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/ctf_create_ctfdat/ctf_create_ctfdat_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      done
    </td>
    <td>
      
    </td>
    <td>
      Done
    </td>
    <td>
      Done
    </td>
    <td>
      Ok
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/ctf_estimate_from_micrograph/ctf_estimate_from_micrograph_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/ctf_estimate_from_psd/main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/ctf_group/ctf_group_main.cpp
    </td>
    <td>
      roberto
    </td>
    <td>
      done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/ctf_profile/ctf_profile_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Has been moved to [[ImageJ]]
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      
    </td>
    <td>
      app/prog/ctf_view/ctf_view_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Has been moved to [[ImageJ]]
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/denoise/denoise_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      merged in xmipp_transform_filter
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/detect_missing_wedge/detect_missing_wedge_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_tomo_detect_missing_wedge
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/detect_structures/detect_structures_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      0
    </td>
    <td>
      app/prog/edit/edit_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/enhance_contrast/enhance_contrast_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_volume_enhance_contrast
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/filter/filter_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      merged in xmipp_transform_filter
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/filter_projections/filter_projections_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/find_center2d/find_center2d_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_image_find_center
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/find_center3d/find_center3d_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_volume_find_symmetry
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/fourier_filter/fourier_filter_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      merged in xmipp_transform_filter
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/header_apply/header_apply_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      removed, now use transform_geometry
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/header_assign/header_assign_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      header_main.cpp
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/header_extract/header_extract_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      header_main.cpp
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/header_print/header_print_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      header_main.cpp
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/header_reset/header_reset_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      header_main.cpp
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/histogram/histogram_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      renamed to image_histogram
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      0
    </td>
    <td>
      app/prog/image_import/image_import_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      Nothing to do in fact
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/make_spectra/make_spectra_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_image_rotational_spectra
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mask_design/mask_design_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mask/mask_main.cpp
    </td>
    <td>
      aerey
    </td>
    <td>
      Done
    </td>
    <td>
      transform_mask
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mean_shift/mean_shift_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      merged in xmipp_transform_filter
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/metadata_histogram/metadata_histogram_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/metadata_operate/metadata_operate_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      already removed
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/metadata_split/metadata_split_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/metadata_utilities/metadata_utilities_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/micrograph_downsample/micrograph_downsample_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      transform_downsample
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      
    </td>
    <td>
      app/prog/micrograph_mark/micrograph_mark_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/micrograph_phase_flipping/micrograph_phase_flipping_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_ctf_phase_flip
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/micrograph_scissor/micrograph_scissor_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mirror/mirror_main.cpp
    </td>
    <td>
      roberto
    </td>
    <td>
      done
    </td>
    <td>
      transform_mirror
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/ml_align2d/ml_align2d_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/ml_align3d/ml_align3d_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mlf_align2d/mlf_align2d_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mlf_refine3d/mlf_refine3d_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mlf_tomo/mlf_tomo_main.cpp
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/ml_refine3d/ml_refine3d_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/ml_tomo/ml_tomo_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/morphology/morphology_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_transform_morphology
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mpi_angular_class_average/mpi_angular_class_average_main.cpp
    </td>
    <td>
      aerey
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      Done
    </td>
    <td>
      Done
    </td>
    <td>
      Ok
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mpi_angular_projection_matching/mpi_angular_projection_matching_main.cpp
    </td>
    <td>
      aerey
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mpi_angular_project_library/mpi_angular_project_library_main.cpp
    </td>
    <td>
      aerey
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mpi_classify_CL2D/class_averages.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      0
    </td>
    <td>
      app/prog/mpi_common_lines/mpi_common_lines_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mpi_create_projection_library/mpi_create_projection_library_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Renamed as mpi_angular_project_library
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mpi_ctf_correct_idr/mpi_ctf_correct_idr_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mpi_ml_align2d/mpi_ml_align2d_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mpi_ml_align3d/mpi_ml_align3d_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mpi_mlf_align2d/mpi_mlf_align2d_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mpi_mlf_refine3d/mpi_mlf_refine3d_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mpi_mlf_tomo/mpi_mlf_tomo_main.cpp
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mpi_ml_refine3d/mpi_ml_refine3d_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mpi_ml_tomo/mpi_ml_tomo_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mpi_nma_alignment/mpi_nma_alignment_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mpi_projection_real_shears/mpi_projection_real_shears_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      integrated in xmipp projection programs
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mpi_reconstruct_art/mpi_reconstruct_art_main.cpp
    </td>
    <td>
      Kino
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mpi_reconstruct_fourier/mpi_reconstruct_fourier_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mpi_reconstruct_wbp/mpi_reconstruct_wbp_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mpi_run/mpi_run_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mpi_sort_images/mpi_sort_images_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_mpi_image_sort
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/mpi_xray_project/mpi_xray_project_main.cpp
    </td>
    <td>
      Kino
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/nma_alignment/nma_alignment_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/normalize/transform_normalize_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_transform_normalize
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/operate/operate_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_image_operate
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      0
    </td>
    <td>
      app/prog/pdb_dictionary/pdb_dictionary_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      0
    </td>
    <td>
      app/prog/pdb_project_on_dictionary/pdb_project_on_dictionary_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/phantom_create_micrograph/phantom_create_micrograph_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/phantom_create/phantom_create_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      0
    </td>
    <td>
      app/prog/phantom_create_random/phantom_create_random_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Partially included in xmipp_phantom_simulate_microscope
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/phantom_project/phantom_project_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/phantom_simulate_microscope/phantom_simulate_microscope_main.cpp
    </td>
    <td>
      aerey
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/phantom_transform/phantom_transform_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/projection_real_shears/projection_real_shears_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      integrated in xmipp projection programs
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/project_tomography/project_tomography_main.cpp
    </td>
    <td>
      Kino
    </td>
    <td>
      Done
    </td>
    <td>
      tomo_project
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/psd_enhance/psd_enhance_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_ctf_enhance_psd
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/psd_sort/psd_sort_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_ctf_sort_psds
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/randomize_angles/randomize_angles_main.cpp
    </td>
    <td>
      aerey
    </td>
    <td>
      Done
    </td>
    <td>
      Merge into metadata_operate
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/range_adjust/range_adjust_main.cpp
    </td>
    <td>
      Kino
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_transform_range_adjust
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/reconstruct_art_pseudo/reconstruct_art_pseudo_main.cpp
    </td>
    <td>
      Kino
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/reconstruct_art/reconstruct_art_main.cpp
    </td>
    <td>
      Kino Suicide
    </td>
    <td>
      Incredibilibily Done!
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/reconstruct_fourier/reconstruct_fourier_main.cpp
    </td>
    <td>
      josem
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/reconstruct_wbp/reconstruct_wbp_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/resolution_fsc/resolution_fsc_main.cpp
    </td>
    <td>
      Kino
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/resolution_ssnr/resolution_ssnr_main.cpp
    </td>
    <td>
      Kino
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/rotate/rotate_main.cpp
    </td>
    <td>
      Josem
    </td>
    <td>
      Done
    </td>
    <td>
      transform_geometry
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/scale_pyramid/scale_pyramid_main.cpp
    </td>
    <td>
      Josem
    </td>
    <td>
      Done
    </td>
    <td>
      insert into transform_geometry
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/scale/scale_main.cpp
    </td>
    <td>
      Josem
    </td>
    <td>
      Done
    </td>
    <td>
      transform_geometry
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      0
    </td>
    <td>
      app/prog/selfile_compare/selfile_compare_main.cpp
    </td>
    <td>
      -
    </td>
    <td>
      Done
    </td>
    <td>
      removed, now on metadata_utilities
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      0
    </td>
    <td>
      app/prog/selfile_copy/selfile_copy_main.cpp
    </td>
    <td>
      -
    </td>
    <td>
      Done
    </td>
    <td>
      removed, now on metadata_utilities
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      0
    </td>
    <td>
      app/prog/selfile_delete/selfile_delete_main.cpp
    </td>
    <td>
      -
    </td>
    <td>
      Done
    </td>
    <td>
      removed, now on metadata_utilities
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      0
    </td>
    <td>
      app/prog/selfile_move/selfile_move_main.cpp
    </td>
    <td>
      -
    </td>
    <td>
      Done
    </td>
    <td>
      removed, now on metadata_utilities
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      0
    </td>
    <td>
      app/prog/selfile_select/selfile_select_main.cpp
    </td>
    <td>
      -
    </td>
    <td>
      Done
    </td>
    <td>
      removed, now on metadata_utilities
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/separate_objects/separate_objects_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_image_separate_objects
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/series_remove_fluctuations/series_remove_fluctuations_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_tomo_remove_fluctuations
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/shift/shift_main.cpp
    </td>
    <td>
      Josem
    </td>
    <td>
      Done
    </td>
    <td>
      transform_geometry
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/show/show_main.cpp
    </td>
    <td>
      Josem
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/sort_by_statistics/sort_by_statistics_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_image_sort_by_statistics
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/spider_extract_angles/spider_extract_angles_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_metadata_convert_to_spider
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/spider_generate_count/spider_generate_count_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_metadata_convert_to_spider
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/spider_rename/spider_rename_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_metadata_convert_to_spider
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/spider_translate/spider_translate_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_metadata_convert_to_spider
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      0
    </td>
    <td>
      app/prog/stack_create/stack_create_main.cpp
    </td>
    <td>
      Kino
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_convert_image
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/statistics/statistics_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_image_statistics
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/symmetrize/symmetrize_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_transform_symmetrize
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/template_mpi/template_mpi_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Nothing to do in fact
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/template_threads/template_threads_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Nothing to do in fact
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/test_program/main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Nothing to do in fact
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/test_sql/main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Nothing to do in fact
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/threshold/threshold_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_transform_threshold
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/tomo_extract_subvolume/tomo_extract_subvolume_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/try_symmetry/try_symmetry_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      xmipp_transform_symmetrize
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      0
    </td>
    <td>
      app/prog/virus_vertex/virus_vertex_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      Moved to unused
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/volume_reslice/volume_reslice_main.cpp
    </td>
    <td>
      Kino
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/volume_segment/volume_segment_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/window/window_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/xray_import/xray_import_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/xray_project/xray_project_main.cpp
    </td>
    <td>
      Kino
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
  <tr>
    <td>
      1
    </td>
    <td>
      app/prog/xray_psf_create/xray_psf_create_main.cpp
    </td>
    <td>
      COSS
    </td>
    <td>
      Done
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
    <td>
      
    </td>
  </tr>
</table>

