Whenever we want to update the API documentation at http://libical.github.io/libical/apidocs

Make sure you have Doxygen installed; else this will fail.

Like so:

    git checkout 3.0 #your stable branch

    mkdir build-apidox; cd build-apidox

    cmake -G Ninja .. && ninja docs

    git checkout gh-pages

    cd ..; rm -rf apidocs; cp -dpr build-apidox/apidocs/html apidocs

    git add apidocs #make sure to include any newly generated files

    git commit -m "update apidox" --no-verify . && git push

view it on http://libical.github.io/libical/apidocs/index.html  (might take a couple minutes to update)

    add the generated build-apidox/libical.tag file to the github release
