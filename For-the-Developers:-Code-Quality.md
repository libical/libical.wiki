### Introduction ###

"I insist on code quality" --Allen

This means:

1. No build failures on supported platforms (obviously including our [Continuous Integration ("CI") systems](https://github.com/libical/libical/actions)
2. No compiler warnings allowed using "strict" (strict being a relative term) compiler warning options
3. No [splint](http://www.splint.org) issues using -weak checking
4. No serious [Coverity Scan](http://scan.coverity.com) issues
5. No serious [scan-build](http://clang-analyzer.llvm.org/scan-build.html) issues
6. No static checking issues (see below)
7. No failed regression tests
8. Coding Style is very strictly enforced
9. (A goal) API documentation must be complete
10. Each source file must have a proper license and copyright header (Krazy tests for this)
11. Other stuff as I think of it

We want to be as portable as possible. We welcome ports to platforms we haven't encountered previously.

#### Compiler Warnings ####

See the top-level CMakeLists.txt for the options we use for each compiler.  Expect those options to get stricter over time.  Feel free to suggest compiler options that increase our code quality.

Since 4.0 we build using OpenSSF compiler-hardened options.  See [openssf-c.cmake](https://github.com/libical/libical/blob/4.0/cmake/modules/openssf-c.cmake) and [openssf-cpp.cmake](https://github.com/libical/libical/blob/4.0/cmake/modules/openssf-cpp.cmake).

OpenSSF compiler-hardening options from https://best.openssf.org/Compiler-Hardening-Guides/Compiler-Options-Hardening-Guide-for-C-and-C++.

#### Continuous Integration ####

We use [Github Action](https://github.com/libical/libical/actions) to perform CI for libical.

#### Lint Checking ####

We use [Splint](https://www.splint.org) for lint checking our source code.  I'd love to have lint-checking as part of the CI reporting, but until then we run it by hand and fix the issues as part of the pre-release checklist.

#### Static Analysis ####

We run these tools regularly to enforce code quality:

* [scan-build](http://clang-analyzer.llvm.org/scan-build.html)

* [clang-tidy](https://clang.llvm.org/extra/clang-tidy/)

* [cppcheck](http://cppcheck.sourceforge.net) are tools we like for static code analysis.

#### Coding Style ####

[[Coding Style|For-the-Developers:-Coding-Style]] is enforced.

#### API Documentation ####

We use [Doxygen](http://www.doxygen.org) to generate our [API Documentation](http://libical.github.io/libical/apidocs) and put the result on our [GitHub provided webspace](http://libical.github.io/libical).  At this time our API Documentation is horrible and needs a lot of attention (see https://github.com/libical/libical/issues/175), so one of our long term goals is to get the API Documentation into shape with full coverage.
