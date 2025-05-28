```
cd <builddir>
ninja build-book
git checkout gh-pages
rm -rf ../book
cp -dpr  ./book ../book
git add ../book
git commit -m "Update the Book" ../book
git push
```
