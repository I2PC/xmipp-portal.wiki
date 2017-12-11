


Test 1) project 9600 times a 64 volume Test 2) project 9600 times a 256 volume Test 3) project 9600 times a 512 volume

In the first case the disk speed is the main limitation, in the second memory and cpu are the main concern. In the third case memory usually is the problem
## Volume 64

<pre>
CLAUDE

4  6m12.791s  3  8m11.487s  1  24m3.073s

JUMILLA  (cpus) (real time)  15   169.2s(holiday)   7    322.3s(fholiday)   3    723.5s(holiday)   1  2156.6s(fholiday)

MAGERIT 31    26m8.557s 17    16m34.820s 7    17m57.629s 3    17m52.319s 1    57m5.625s

TRUENO  (cpus) (real time) 7+1    2m50.715s 3+1    5m31.460s 1+1    16m25.818s

VERMEER  (cpus) (real time)  15    31m59.879s  7     33m0.736s  3     44m52.346s  1     86m13.682s

</pre>
## 256 volume

<pre>
CLAUDE
 4 450m53.906s
 3 544m31.256s

JUMILLA  15  10123.6     2.8h    (holiday)   7   21382.4 ->  6h  (holiday)   3   50510.5 -> 14h (Monday)

MAGERIT 31    88m19.505s 17    179m50.812s 7    382m9.063s 3    891m21.827s

TRUENO 7+1    173m55.422s 3+1    405m2.317s 1+1    1212m58.331s

VERMEER 15    167m10.104s -> 2.8h  7     345m54.166s -> 5.75h  3     737m46.482s -> 12.3h  1    2111m47.242s -> 35.2h </pre>
## 512 volume

CLAUDE<pre>
 4  3357m27.582s
</pre>

-- [[Main.RobertoMarabini]] - 06 Nov 2007
