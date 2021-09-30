This instruction also should be applicable to the Ubuntu family.

# Prerequisites

Some build tools and package development tools are required. Make sure install
the tools.

    sudo apt install build-essential dpkg-dev libpulse-dev

# Prepare & build

Install pulseaudio and requisite packages to build pulseaudio.

    sudo apt install pulseaudio
    sudo apt build-dep pulseaudio

Fetch the pulseaudio source.

    apt source pulseaudio

You'll see a directory called `pulseaudio-<ver>` in your current directory where `<ver>` is the version of pulseaudio on your system. We're using 11.1 here as an example, but on your system it may well be different.

Enter into the directory and build the pulseaudio package.

    cd pulseaudio-11.1
    ./configure

Finally, let's build xrdp source / sink modules. You'll have two .so files
`module-xrdp-sink.so` and `module-xrdp-source.so`.

    git clone https://github.com/neutrinolabs/pulseaudio-module-xrdp.git
    cd pulseaudio-module-xrdp
    ./bootstrap && ./configure PULSE_DIR=`pwd`/..
    make

# Notes 

Ubuntu 18.04 with xrdp 0.9.5 will not have ```xrdp-sink``` device appear unless ```/etc/xrdp/pulse/default.pa``` is replaced with the following content:
```
.nofail
.fail
load-module module-augment-properties
load-module module-always-sink
.ifexists /usr/lib/pulse-11.1/modules/module-xrdp-sink.so
load-module /usr/lib/pulse-11.1/modules/module-xrdp-sink.so
.endif
.ifexists /usr/lib/pulse-11.1/modules/module-xrdp-source.so
load-module /usr/lib/pulse-11.1/modules/module-xrdp-source.so
.endif
load-module module-native-protocol-unix
```
Check your xrdp version ```sudo stdbuf -o0  xrdp -v | grep Version```
More information [here - xrdp issue 1013](https://github.com/neutrinolabs/xrdp/issues/1013).
