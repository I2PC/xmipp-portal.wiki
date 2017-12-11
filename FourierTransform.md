
 _mrc_) we are ready to calculate their corresponding fourier transform.

<pre>
#!/bin/bash
#create directory
for i in *.img
   do
   temp=`basename $i .img`;
   mkdir $temp
   mv $temp.img $temp/.
   cd $temp
   ln -s $temp.img IN
   
   mv OUT $temp.fft
   rm IN OUT
   cd ..
done
</pre>

Apart from the fourier transform operation (shown in green in the script shown before) we create a new folder for each .fft generated. The idea is to locate each _.fft_ file in a separated folder. As we will see later, this is very recommendable for the future image processing.

-- [[Main.JavierRodriguez]] - 12 Mar 2007
