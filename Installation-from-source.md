[Official guide](http://gmatcentral.org/display/GW/GMAT+CMake+Build+System) - somewhat obsolete
### Ubuntu 16.04

1. Download and unpack the [source](https://sourceforge.net/projects/gmat/files/GMAT/GMAT-R2016a/GMAT-src_and_data-R2016a.zip/download)
2. Install the dependencies' dependencies
`
sudo apt-get install libgtk2.0-dev csh libgl1-mesa-dev libglu1-mesa-dev libgtk2.0-dev csh
`
3. `cd GMAT-R2016a/depends`
4. Get the [configure.sh](https://gist.githubusercontent.com/kazeevn/2ba53b41dc2bc0f859bd68e1f836be25/raw/9f98f077c2530f039e9ef331c5c5d2dc44d6d0ca/configure.sh) with the fixed cspice download
5. Download and build dependencies via `./configure.sh`
6. `cd GMAT-R2016a/build && build.sh`
7. The binary will be in `GMAT-R2016a/application/bin`