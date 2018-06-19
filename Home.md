Build howto.

1. Install python 2.7
1. install yaml support for python: `pip install pyyaml`
1. Install vagrant
1. Install Conan
1. Install cmake
1. Run "vagrant up windows" from packaging/vagrant folder (or "vagrant up" for all environments)
1. rename build to build.py
1. edit vagrant build in build.py to use `rmdir /s /q` instead if `rm -fr`. Duplicate command for each folder, as rmdir doesn't support multiple targets
1. run `build.py vagrant --clean --version 12 5 msvc2015-win64 c:\GitHub\wkhtmltopdf`
