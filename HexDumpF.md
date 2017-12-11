

## Hexdump of floats considering endianness


```

#include <stdio.h>
#include <stdlib.h>

// Read in reverse/normal order --------------------------------------------
size_t FREAD(void *dest, size_t size, size_t nitems, FILE *fp, int reverse)
{
    size_t retval;
    if (!reverse)
        retval = fread(dest, size, nitems, fp);
    else
    {
        char *ptr = (char *)dest;
        int end = 0;
        int i, n;
        retval = 0;
        for (n = 0; n < nitems; n++)
        {
            for (i = size - 1; i >= 0; i--)
            {
                if (fread(ptr + i, 1, 1, fp) != 1)
                {
                    end = 1;
                    break;
                }
            }
            if (end)
                break;
            else
                retval++;
            ptr += size;
        }
    }
    return retval;
}

int main(int argc, char **argv)
{
    FILE *fh = fopen(argv[1], "r");
    long int i=0;
    int reversed=atoi(argv[2]);
    while (!feof(fh))
    {
        float f;
        FREAD(&f,sizeof(float),1,fh,reversed);
        printf("%d %f\n",i,f);
        i++;
    }
    fclose(fh);
}


```

Compile with


```

   gcc -o hexdumpF hexdumpF.c 


```

Use as


```

   ./hexdumpF binaryFile 0 > textFile    (do not reverse endian)
   ./hexdumpF binaryFile 1 > textFile    (do reverse endian)


```

-- [[Main.CoSS]] - 07 Aug 2009
