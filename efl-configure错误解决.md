autopoint can not find
  fix：apt-get install autopoint
Systemd dependency requested but not found
fix：--disable-systemd
Cannot find libjpeg
fix：注释
Package requirements (gstreamer-1.0) were not met
fix：--disable-gstreamer1
pkg-config missing luajit >= 2.0.0
fix：注释
pkg-config missing fribidi >= 0.19.2
fix：注释
Software Xlib dependencies not found
fix：--disable-xinput2 --with-x11=none
Gif dependencies not found 
fix：注释
JPEG dependencies not found
fix: --disable-image-loader-jpeg
Tiff dependencies not found
fix: --disable-image-loader-tiff
Package requirements (poppler-cpp >= 0.12) were not met
fix: --disable-poppler
Package requirements (libspectre) were not met
fix: --disable-spectre
Package requirements (libraw) were not met
fix: --disable-libraw
Package requirements (librsvg-2.0 >= 2.14.0 cairo >= 1.0.0) were not met
fix: --disable-librsvg
pkg-config missing mount >= 2.18.0
fix: --disable-libmount
Package requirements (sndfile) were not met
fix: 注释（want_sndfile="no"）
pkg-config missing bullet >= 2.80
fix：注释
Package requirements (luajit >= 2.0.0) were not met
fix：注释
//最终执行的命令
./configure --prefix="${SYSROOT}/usr" --host=aarch64-linux-android CFLAGS="--sysroot $SYSROOT" --disable-systemd --disable-xinput2 --with-x11=none --disable-image-loader-jpeg --disable-image-loader-tiff --disable-poppler --disable-spectre --disable-libraw --disable-librsvg --disable-libmount --disable-gstreamer1