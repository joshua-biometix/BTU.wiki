To run the BTU, you will a Linux environment with the following software/packages/BASH command line utilities installed:

1) convert - convert between image formats as well as resize an image, blur, crop, despeckle, dither, draw on, flip, join, re-sample, and much more.

2) Python 2.7.x with the following packages: os, sys, getopt, shutil, json, subprocess, numpy, magic

3) NIST NBIS software: http://www.nist.gov/itl/iad/ig/nbis.cfm (amd 64bit pre-compiled binaries will be included in the BTU repo).



The following command format is used to execute the BTU (via the terminal):

python btu_convert.py -i <input_file>  -f <image_format> [-o <output_file>]

For example:

              python btu_convert.py -i file.eft  -f wsq -o file_new.eft


You can also specify an input directory and output directory to process a number of NIST files at once with:


              python btu_convert.py -i /home/user/input_dir/  -f wsq -o /home/user/output_dir/


