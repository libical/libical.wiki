### Intro ###
This page describes how to use the vzic program to update the libical builtin zoneinfo database.

### Preparations ###
1. Retrieve the most recent tzdata from IANA from http://www.iana.org/time-zones<br>
    Look for a gzip-compressed tar file (a "tarball") named tzdata2015f.tar.gz, for example.

2. Uncompress and untar the "tarball" files into a new folder:

        % cd <to folder where you saved the downloaded tarball>
        % mkdir tzdata2015f
        % cd tzdata2015f; tar xvfz ../tzdata2015f.tar.gz; cd ..

### Building vzic ###
1. clone it some place.  git clone git@github.com:libical/vzic.git
2. cd vzic
3. edit the top-level Makefile. you'll probably need to modify the OLSON_DIR variable, but otherwise nothing else should need to be changed, unless you need a different PRODUCT_ID or TZID_PREFIX.
4. make -B

### Running vzic ###