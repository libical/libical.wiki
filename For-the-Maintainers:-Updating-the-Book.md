```
git checkout master

mkdir build-book; cd build-book

cmake -G Ninja ..

ninja build-book

git checkout gh-pages

rm -rf ../book

cp -dpr  ./book ../book

git add ../book

git commit -m "Update the Book" ../book

git push

cd .. && rm -rf build-book
```

See https://libical.github.io/libical/book/index.html
