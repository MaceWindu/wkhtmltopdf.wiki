Build howto.

1. Install python 2.7
1. install yaml support for python: `pip install pyyaml`
1. Install vagrant
1. Install Conan
1. Install cmake
1. Run "vagrant up windows" from packaging/vagrant folder (or "vagrant up" for all environments)
1. rename build to build.py
1. edit vagrant build in build.py to fix `rm -fr` to use rmdir commands
```py
        for d in ('qt', 'app', 'wkhtmltox'):
            if os.path.exists(os.path.join(tgt_dir, d)):
                shell('rmdir /Q /S %s' % os.path.join(tgt_dir, d))
            os.makedirs(os.path.join(tgt_dir, d))
```
1. edit vagrant build in build.py to replace touch command with echo
```
shell('touch %s/qt_configured' % tgt_dir)
```
```
shell('echo.>%s/qt_configured' % tgt_dir)
```
1. run `build.py vagrant --clean --version 12 5 msvc2015-win64 PATH_TO\wkhtmltopdf`

build will fail trying to load winreg module, but we don't care, as it needed only for installer generation and we only need binaries