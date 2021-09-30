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

The last of these commands may fail, as CentOS does not package some of the modules needed to completely build pulseaudio. On 8.4, the following packages are required. Each of the dropdowns here contains the commands to build and install the required package from source.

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
    ./bootstrap && ./configure PULSE_DIR=~/rpmbuild/BUILD/pulseaudio-10.0
    make

