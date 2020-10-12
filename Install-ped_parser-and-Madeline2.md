### Optional install for Pedigree graphs

```python3 -m pip install ped_parser```

Madeline - from https://madeline.med.umich.edu/madeline/

```
apt-get install cmake libxml2-dev build-essential gettext
cd /tmp
git clone https://github.com/piratical/Madeline_2.0_PDE.git 
cd Madeline_2.0_PDE/
# edit CMakeLists.txt and change line from 3.1 to "CMAKE_MINIMUM_REQUIRED(VERSION 3.3)"
cmake . # dot is important
make
make install # Optional step, otherwise need absolute path in settings
```

Then change settings:

```settings.PEDIGREE_MADELINE2_COMMAND = "madeline2"```

