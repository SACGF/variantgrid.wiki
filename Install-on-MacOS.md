### MacOS Tips

Best bet is to use homebrew to install many of the binary dependencies:
```
brew install numpy
brew install samtools
# probably more brew install binaries that I did historically that should be mentioned here
```

Some tricks, for bgzip:
```
brew install libomp
CPPFLAGS="-I/opt/homebrew/include" pip install bgzip
```
Django's GeoDjango needs to be pointed at the Homebrew GDAL/GEOS libraries in your settings file. Don't
copy version numbers from here — find yours:

```
brew install gdal geos
ls /opt/homebrew/lib/libgdal*.dylib /opt/homebrew/lib/libgeos_c*.dylib
```

Then in your `variantgrid/settings/env_developers/<hostname>.py`:

```
GDAL_LIBRARY_PATH = "/opt/homebrew/lib/libgdal.dylib"
GEOS_LIBRARY_PATH = "/opt/homebrew/lib/libgeos_c.dylib"
```

We've also been trying using Conda for MacOS since it bundles binaries - see the environment.yml (though this is not guarenteed to be up to date).
It is recommended MacOS only be used for development, not as a server.