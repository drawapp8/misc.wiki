* 0.install deps
```
yum install subversion pkgconfig python perl gcc-c++ bison \
flex gperf nss-devel nspr-devel gtk2-devel glib2-devel freetype-devel \
atk-devel pango-devel cairo-devel fontconfig-devel GConf2-devel \
dbus-devel alsa-lib-devel libX11-devel expat-devel bzip2-devel \
dbus-glib-devel elfutils-libelf-devel libjpeg-devel \
mesa-libGLU-devel libXScrnSaver-devel \
libgnome-keyring-devel cups-devel libXtst-devel libXt-devel pam-devel
yum install lighttpd php-cli dwdiff
```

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
