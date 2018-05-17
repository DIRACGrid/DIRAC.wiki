
## 1. Workflow description

The workflow to be executed in this tutorial is based on the _mandelbrot_ application to create bitmap images:

https://github.com/bregeon/mandel4ts

The workflow is composed of several steps and the final result is a bitmap image of size (7680, 4320) pixels. Each step of the workflow is realized by a transformation, which consists of several jobs. Here a brief description of the different steps:
  1. The first transformation (**image slices production**) creates several jobs, each one producing an image slice of 200 lines. In order to produce the whole image (4320 lines), 21 jobs are needed. These jobs execute the mandelbrot application with all identical parameters except the line number parameter -L, which varies from 1 to 21::

        ./mandelbrot.py -P 0.0005 -M 1000 -L 00i -N 200

Each job produces a data_00i*200.txt file which is saved on the Catalog.  

  2. The second transformation (**image slices merging**) merges the results of the first transformation grouping files by 7 and producing 3 merged files:

      ./merge_data.py 

Each job produces a merged_data_*.txt file.

  3. The third transformation (**image building**) produces the final bitmap image starting from the merged files produced in the previous step:

      ./build_merged_img.py

  4. Finally the fourth transformation (**removal**) removes the intermediate files produced by the transformations in steps 1. and 2. 

## 2. Practical informations

For this tutorial we will use a Testbed DIRAC instance. In order to access to this instance, follow the instructions below. The link to the web portal for Job and Transformation monitoring is:
https://cctbdirac01.in2p3.fr/DIRAC/

### 2.1 Client installation

    wget --no-check-certificate https://github.com/DIRACGrid/DIRAC/raw/master/Core/scripts/dirac-install.py
    python dirac-install.py -r v6r19p20 -v
    source bashrc (or source cshrc)
    dirac-proxy-init -x
    dirac-configure -S Dirac-Test -C dips://cctbdirac01.in2p3.fr:9135/Configuration/Server 
    dirac-proxy-init 

### 2.2 Create the transformations

Retrieve scripts for the transformation creation from::

    git clone https://github.com/arrabito/DIRAC_TS_Tutorial

Before creating the transformations you can submit a simple mandelbrot job and inspect the result:
  
   python submit_wms.py 1

This is a similar job of those that will be created by the first transformation. Now you can start creating the transformations to execute the whole workflow. Note that you can create the first 3 transformations togheter without waiting for the previous ones to be completed. Only the last one, which remove all intermediate produced data, must be launched of course after the third transformation is completed. *Note* that before creating the 4 transformations, you should slightly customize the submission scripts with your 'dirac user name', e.g.:

    ########################################
    # Modify here with your dirac username 
    owner = 'larrabito'
    ########################################

since this is used for your output path and also for the owner metadata.

according to your dirac nickname. In order to distinguish the data produced by the different students during the tutorial when using meta-data queries, we have also introduced a special "owner" meta-data that you should also update in the submit_ts_step%i.py (i=1,2,3)::

      metadata = json.dumps( {"application":"mandelbrot","image_type":"raw","owner":"**larrabito**"} )

  **1. First transformation (step1)**::

  * Edit submit_ts_step1.py and look at the different sections (Job description, Transformation description).
  * Submit the transformation::

        python submit_ts_step1.py 

  * You will be prompted a name for the Transformation. For pratctical reasons during the hands-on session, prepend your 'initials' to the name of the transformation, e.g.::

        la_step1

  * Go to the TransformationMonitor on the web portal: https://cctbdirac01.in2p3.fr/DIRAC/. You should see your transformation (and also those of other students). Click on the transformation and go to Action/Extend on the context menu. Here we you can choose of how many jobs your transformation will be composed of. Ib order to create the whole image, we need 21 jobs. So extend the transformation of 21. Onserve the status changes of the different columuns in the TransformationMonitor.

  **2. Second transformation (merging step)**::

  * Edit submit_ts_step2.py and observe how input data are attached to the transformation:

     inputMetaquery = json.dumps( {"application":"mandelbrot","image_type":"raw","owner":owner} )
     t.setFileMask(inputMetaquery) # catalog query is defined here

  * Submit the transformation::

        python submit_ts_step2.py 

  **3. Third transformation (build final image step)**::

  * Edit submit_ts_step3.py and observe how input data are attached to the transformation:

       inputMetaquery = json.dumps( {"application":"mandelbrot","image_type":"raw","owner":"larrabito"} )
       t.setFileMask(inputMetaquery) # catalog query is defined here

     and which metadata are attached to the output data:

       outputMetadata = json.dumps( {"application":"mandelbrot","image_type":"merged","owner":"larrabito"} )
  * Submit the transformation::

        python submit_ts_step3.py 

  * Monitor the 3 transformations progress from the TransformationMonitor and browse the FileCatalog to look at the produced files

     FC:/> ls /vo.france-grilles.fr/user/l/larrabito/mandelbrot/images/

  * When the step 3 transformation is completed you can retrieve the final image:

       dirac-dms-get-file /vo.france-grilles.fr/user/[initial]/[owner]/mandelbrot/images/final/merged_image.bmp

  * Browse the FileCatalog

  **4. Remove the intermediate files**::

  * Edit submit_ts_step4.py and observe the Type and the Body of the transformation. In this case no jobs are submitted but rather removal requests to the Request Management System.

  * Submit the transformation::

        python submit_ts_step4.py 


 


  








   