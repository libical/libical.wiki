Whenever we want to update the API documentation at http://libical.github.io/libical/apidocs

Make sure you have Doxygen installed; else this will fail.

Like so:

    git checkout 3.0
       OR
    git checkout master

    mkdir build-apidox; cd build-apidox

    cmake -G Ninja .. && ninja docs

    git checkout gh-pages

    cd ..; rm -rf v3/apidocs; cp -dpr build-apidox/apidocs/html v3/apidocs
       OR
    cd ..; rm -rf v4/apidocs; cp -dpr build-apidox/apidocs/html v4/apidocs

    git add v[34]/apidocs #make sure to include any newly generated files

    git commit -m "update apidox" --no-verify . && git push

    rm -rf build-apidox

view it on http://libical.github.io/libical/apidocs/index.html  (might take a couple minutes to update)

    add the generated build-apidox/libical.tag file to the github release
