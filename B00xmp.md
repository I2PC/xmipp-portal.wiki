
 <pre>
;run in spider version spider_linux_mpfftw_opt64
[num_focus_grp]=43
[image_number]=1
;[stack_name]=data

; create one directory per defgrp FR G [datadir]./data{***[i]}

;DO LB1 [i]=5,[num_focus_grp] DO LB1 [i]=1,[num_focus_grp] ; gets number of images of the stack FI X [num_img],[num_row],[num_sam] data{***[i]}@ (26,2,12)

; create new directory for this group VM mkdir -p [datadir]

DO LB2 [j]=1,[num_img] cp data{***[i]}@{*****[j]} [datadir]/image{*****[image_number]} [image_number] = [image_number] + 1 LB2

LB1

en d

</pre>

-- [[Main.RobertoMarabini]] - 04 Jun 2008
