* 1.install gclient
```
XX Fetch depot_tools: git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
svn co http://src.chromium.org/chrome/trunk/tools/depot_tools/
export PATH=$PATH:/work/tools/depot_tools
```

* 2.
```
mkdir crosswalk-src
cd crosswalk-src
gclient config --name=src/xwalk git://github.com/crosswalk-project/crosswalk.git
gclient sync

https://crosswalk-project.org/contribute/building_crosswalk.html

```
