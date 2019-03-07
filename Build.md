Welcome to the Stage wiki!

```
$ mkdir stage4
$ cd stage4
$ pwd

//
$ cmake -DCMAKE_INSTALL_PREFIX=/opt/ros/kinetic -DCMAKE_BUILD_TYPE=RELEASE ..
//
$ cmake -DCMAKE_INSTALL_PREFIX=/opt/ros/melodic -DCMAKE_BUILD_TYPE=RELEASE ..

$ make
$ sudo make install
```

* Build deb package
  * https://www.cmiss.org/cmgui/wiki/BuildingUbuntuPackagesFromSource