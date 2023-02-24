# Yocto recipe example

The following Yocto recipe `discover_1.2.0.bb` can be used to build and install discover on an embedded device. It depends of cjson recipe.

```
DESCRIPTION = "Automatic and decentralized discovery and monitoring library in C"
AUTHOR = "Joel Guittet"
HOMEPAGE = "https://github.com/joelguittet/c-discover"
SECTION = "libs"
LICENSE = "MIT"
LIC_FILES_CHKSUM = "file://LICENSE;md5=45204ecdc5c1c56d528ec399f12c4ac5"

inherit cmake pkgconfig

PR = "r2"

S = "${WORKDIR}/git"

# Dependencies
DEPENDS_${PN} = "cjson"
RDEPENDS_${PN} += "cjson"
do_compile[depends] = "cjson:do_populate_sysroot"

# Flags
CFLAGS += " -I${STAGING_DIR_TARGET}/usr/include/cjson/"
CXXFLAGS += " -I${STAGING_DIR_TARGET}/usr/include/cjson/"

# Sources
SRC_URI = " \
    git://github.com/joelguittet/c-discover.git;tag=${PV}-${PR} \
"

# Configuration
do_configure_prepend() {

    # Update UUID4 submodule only
    cd ${WORKDIR}/git
    git submodule update --init lib/uuid4
}

BBCLASSEXTEND = "native nativesdk"
```