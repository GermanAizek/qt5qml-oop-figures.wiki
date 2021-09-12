### Required Packages
```
pkg install git cmake qt5-qmake qt5-buildtools qt5-core qt5-widgets qt5-gui qt5-declarative
```

### Configure and build
```
git clone --recurse-submodules https://github.com/GermanAizek/qt5qml-oop-figures.git
cd qt5qml-oop-figures/container_figures
mkdir build && cd build
cmake ../sources
make
```