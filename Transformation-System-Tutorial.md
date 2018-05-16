
## 1. Workflow description

   You can user the commands below in any Unix machine to get your user credentials in the format and location expected by DIRAC::

    mkdir -p $HOME/.globus
    chmod 700 $HOME/.globus
    openssl pkcs12 -in  $HOME/MyCertificate -clcerts -nokeys -out $HOME/.globus/usercert.pem
    openssl pkcs12 -in  $HOME/MyCertificate -nocerts -out $HOME/.globus/userkey.pem
    chmod 600 $HOME/.globus/usercert.pem $HOME/.globus/userkey.pem

The workflow is based on the mandelbrot application to create images. The final result of the workflow execution is the production of a complete image of (7680, 4320) pixels. The workflow is composed of the following steps:

  1. The first transformation creates several jobs, each running the mandelbrot.py application to create part of the final image. Each job will run the application with the following parameters::

    ./mandelbrot.py -P 0.0005 -M 1000 -L $l -N 200

where $l is the first line of the image. Each job will produce 200 lines of the complete image, starting from the line specified by the $l parameter. In order to produce the complete image (4320 lines), it's necessary to launch 21 jobs. Each job produce a data_$l.txt file. 

2. The second transformation merges the results of the first transformation grouping files by 7 and producing 3 merged files::

    ./merge_data.py 

Each job produce a merged_data_*.txt file.

3. The third transformation produce the final bitmap image starting from the merged files produced in the previous step::

    ./build_merged_img.py

4. Finally the fourth transformation remove the intermediate files produced by Transformations in steps 1. and 2. 

## 2. Client installation

## 3. Create transformations

   