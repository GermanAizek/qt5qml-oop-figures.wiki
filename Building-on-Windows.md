### Required programs and libs

1) download any Windows git client and clone repository with url ( https://github.com/GermanAizek/qt5qml-oop-figures.git )

- Example:
  - download git client [git-scm.com](https://github.com/git-for-windows/git/releases/download/v2.30.0.windows.2/Git-2.30.0.2-64-bit.exe)
  - execute in cmd or powershell
  ```
  git clone --recurse-submodules https://github.com/GermanAizek/qt5qml-oop-figures.git
  cd qt5qml-oop-figures/container_figures
  ```

2) download Qt5 for Windows: [official site](https://download.qt.io/official_releases/qt/5.12/5.12.10/qt-opensource-windows-x86-5.12.10.exe)

3) during the installation stage, select an optional component for your version of Visual Studio (example below)
![Installing a Component](https://github.com/GermanAizek/credit-qml/blob/main/docs/screenshots/qt_install_msvc.jpg)

### Configure and build

4) execute in cmd or powershell
   ```
   mkdir build && cd build
   cmake -DQt5_DIR="<path to Qt lib cmake>" ..
   # Example: cmake -DQt5_DIR="C:/Qt/5.6/msvc2013_64/lib/cmake/Qt5" ..
   ```

5) open *.sln solution with Visual Studio
6) build projects and run it