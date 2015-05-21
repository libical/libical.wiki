### Intro ###
This page describes how to use the vzic program to update the libical builtin zoneinfo database.

### Preparations ###
1. Retrieve the most recent tzdata from IANA from http://www.iana.org/time-zones<br>
    Look for a gzip-compressed tar file (a "tarball") named tzdata2015d.tar.gz, for example.

2. Uncompress and untar the "tarball" files into a new folder:

        % cd <to folder where you saved the downloaded tarball>
        % mkdir tzdata2015d
        % cd tzdata2015d; tar xvfz ../tzdata2014g.tar.gz; cd ..

### Building vzic ###
1. 