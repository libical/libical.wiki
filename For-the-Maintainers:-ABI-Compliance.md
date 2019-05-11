Install [abi-compliance-checker](https://github.com/lvc/abi-compliance-checker) and [abi-dumper](https://github.com/lvc/abi-dumper)

my script to generate the ABI dumps is gen-abi-data-libical-stable.sh
make sure to have tagged the new release, call it v3.0.5

1. create the ABI dumps from the stable version,

     gen-abi-data-libical-stable.sh v3.0.0

2. create the ABI dumps from the new release

     gen-abi-data-libical-stable.sh v3.0.5

my script to compare the ABI dumps is cmp-abi-data-libical.sh<br>
edit this script and change the DEVEL_VERS setting to "3.0.5"

3. compare the ABI dumps

     cmp-abi-data-libical.sh

the standard output will show compatibility and you can look at the web pages reported there as well.<br>
the comparison is stored in the compat_reports directory.
