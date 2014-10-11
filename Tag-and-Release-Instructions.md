### Preparations Checklist
* Builds ok on all supported platforms (no Travis fails)
* Passes all regression tests
* Fix all compile warnings
* Do a Coverity Scan
* Do an ABI Compliance Check
* Make sure ReleaseNotes.txt is up-to-date
* Make sure the LIBICAL_LIB_*_VERSION values in the top-level CMakeLists.txt is up-to-date

### Create the Tag
> git tag -m "Libical X.Y.Z" vX.Y.Z

> git push --tags

### Make a Release on Github
Go to https://github.com/libical/libical releases and make an official release. Push the "Draft a new release" button.

### New APIDOX
Make sure you have [Doxygen](http://www.doxygen.org) installed; else this will fail.

Like so:

> git checkout master

> mkdir build-apidox; cd build-apidox

> make docs

> git checkout gh-pages

> cd ..; rm -rf apidocs; cp -dpr build-apidox/apidocs .

> git commit -m "update apidox" . && git push
