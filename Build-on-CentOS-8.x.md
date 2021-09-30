# General note
For some reason, CentOS 8.4.2105 does not package all of the development RPMs required to build pulseaudio. This makes this process far more complex than it needs to be, as you will also need to build pulseaudio dependencies before building pulseaudio. It is hoped that this will be resolved in future CentOS releases.

# Prerequisites

Some build tools and package development tools are required. Make sure install
the tools.

    sudo dnf groupinstall "Development Tools"
    sudo dnf install rpmdevtools yum-utils
    rpmdev-setuptree

# Prepare & build

Install pulseaudio and requisite packages to build pulseaudio.

    sudo dnf install pulseaudio pulseaudio-libs pulseaudio-libs-devel
    sudo dnf builddep pulseaudio

The last of these commands fails on CentOS 8.4.2105 - see the note above.On this version, the following packages are required. Each of the dropdowns here contains the commands to build and install the required package from source. You may alternatively download a binary from an alternative respository that you trust.

<details>
<summary>sbc-devel</summary>
<pre>
sudo dnf builddep sbc
dnf download --source sbc
rpm --install sbc-*.src.rpm
rpmbuild -bb --noclean ~/rpmbuild/SPECS/sbc.spec
sudo dnf install ~/rpmbuild/RPMS/$(uname -p)/sbc-devel-*.el8*.rpm
</pre>
</details>

<details>
<summary>libatomic_ops-static</summary>
<pre>
sudo dnf builddep libatomic_ops
dnf download --source libatomic_ops
rpm --install libatomic_ops-*.el8.src.rpm
rpmbuild -bb --noclean ~/rpmbuild/SPECS/libatomic_ops.spec
sudo dnf install ~/rpmbuild/RPMS/$(uname -p)/libatomic_ops-static-*.el8.*.rpm
</pre>
</details>

<details>
<summary>webrtc-audio-processing</summary>
<pre>
sudo dnf builddep webrtc-audio-processing
dnf download --source webrtc-audio-processing
rpm --install webrtc-audio-processing-*.el8.src.rpm
rpmbuild -bb --noclean ~/rpmbuild/SPECS/webrtc-audio-processing.spec
sudo dnf install ~/rpmbuild/RPMS/$(uname -p)/webrtc-audio-processing-devel-*.el8.*.rpm
</pre>
</details>

Now you can re-execute this command to install all the remaining pulseaudio dependencies:-

    sudo dnf builddep pulseaudio

Fetch the pulseaudio source and extract. You'll see `~/rpmbuild/BUILD/

    dnf download --source pulseaudio
    rpm --install pulseaudio*.src.rpm

Build the pulseaudio source. In this phase, pulseaudio is not necessarily needed to be built but
configured however there's no way to do only configure.

    rpmbuild -bb --noclean ~/rpmbuild/SPECS/pulseaudio.spec

Finally, let's build xrdp source / sink modules. You'll have two .so files
`module-xrdp-sink.so` and `module-xrdp-source.so`.

    git clone https://github.com/neutrinolabs/pulseaudio-module-xrdp.git
    cd pulseaudio-module-xrdp
    ./bootstrap && ./configure PULSE_DIR=~/rpmbuild/BUILD/pulseaudio-14.0
    make

