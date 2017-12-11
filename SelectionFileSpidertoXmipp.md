



```

grep " 1 " select.spi | awk '{printf "%s%05.0f%s\n","/home/scheres/proteinA/imgs/img", $3,".spi"}' > imgs.sel


```

(Assuming your images are in directory`/home/scheres/proteinA/imgs/` and are called`img?????.spi`.
