## OpenCV dependency

We need a build of OpenCV (minimum version: 3.3.0) with the aruco and ccalib contrib modules. As these two modules are not included in the official OpenCV releases, we are going to build it on our own. 

A CMake project is already configured ready to be build. Run the following commands:

```bash
cd <aruco_unity_directory>
mkdir -p build/opencv/ && cd build/opencv/
cmake -DCMAKE_INSTALL_PREFIX=install/ -G <generator-name> ../../3rdparty/opencv_contrib/
cmake --build . --config Release
```

If you're not familiar with CMake generators, see this [list of generators](https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html) to set the generator-name variable above. On Windows, I use "Visual Studio 15 2017 Win64".

Alternatively, you can follow the [opencv_contrib instructions](https://github.com/opencv/opencv_contrib).

## ArUco Unity library

First, make sure Unity is closed during the installation, unless the installation will fail. Configure the building solution of the ArUco Unity library, compile and install it by running the following commands:

```bash
cd <aruco_unity_directory>/build/
cmake -DCMAKE_INSTALL_PREFIX=.. -DOpenCV_DIR=../../build/opencv/install/ -G <generator-name> ..
cmake --build . --config Release --target INSTALL
```

The installation will copy the library into the `<aruco_unity_directory>/bin`, `<aruco_unity_directory>/lib` and `<aruco_unity_directory>/src/aruco_unity_package/Assets/Plugins` folders. It will also copy the OpenCV libraries.

## ArucoUnity package

Open the `<aruco_unity_directory>/src/aruco_unity_package` folder in Unity. There should be no errors in the Console panel.

A new entry named "ArUco Unity" is in the menu bar. Open it and select "Export package".

![Export ArUco Unity package](https://raw.githubusercontent.com/NormandErwan/aruco-unity/master/docs/images/export_package.jpg)

## Tests

If you want to build and execute the tests, run the following commands:

```bash
cd <aruco_unity_directory>/build/
cmake -DBUILD_TESTS=ON ..
ctest
```

The Google Test dependency will be automatically built. All tests should pass.