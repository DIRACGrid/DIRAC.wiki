
## 1. Workflow description

The workflow is based on the mandelbrot application to create bitmap images. The final result of the workflow execution is the production of a complete image of (7680, 4320) pixels. The workflow is composed of the following steps:

  1. The first transformation creates several jobs, each running the mandelbrot.py application to create part of the final image. Each job will run the application with the following parameters::

    ./mandelbrot.py -P 0.0005 -M 1000 -L $l -N 200

where $l is the first line of the image. Each job will produce 200 lines of the complete image, starting from the line specified by the $l parameter. In order to produce the complete image (4320 lines), it's necessary to launch 21 jobs. Each job produce a data_$l.txt file. 

  2. The second transformation merges the results of the first transformation grouping files by 7 and producing 3 merged files::

    ./merge_data.py 

Each job produce a merged_data_*.txt file.

  3. The third transformation produce the final bitmap image starting from the merged files produced in the previous step::

    ./build_merged_img.py

  4. Finally the fourth transformation remove the intermediate files produced by Transformations in steps 1. and 2. 

## 2. Practical informations

For this tutorial we will use a Testbed DIRAC instance. In order to access to this instance, install the DIRAC client following these instructions::

    wget --no-check-certificate https://github.com/DIRACGrid/DIRAC/raw/master/Core/scripts/dirac-install.py
    python dirac-install.py -V FranceGrid -v
    dirac-proxy-init -x
    dirac-configure -S Dirac-Test -C dips://cctbdirac01.in2p3.fr:9135/Configuration/Server -e COMDIRAC -H yes -D no
  
Edit

## 3. Create transformations

   