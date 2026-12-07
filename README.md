# Inkwell Kindle Touch 3 Prototype

An experimental UI port for the 8th-generation Kindle Basic (KT3). The patch adds device detection and adapts Inkwell's UI to the KT3 display. See the [prototype preview](docs/kt3-home-prototype.png).

## Apply the patch

Use the [upstream Inkwell project](https://github.com/pragyaangaur/Inkwell) at tag v1.3.0 (commit c2543218f2d95b89e9621adb673aebce0b105aeb). From the upstream checkout, run the following commands, substituting the location of this repository.

    git apply --check /path/to/inkwell-kt3-port/patches/kt3-ui-prototype.patch
    git apply /path/to/inkwell-kt3-port/patches/kt3-ui-prototype.patch

Follow the upstream UI build instructions. The patch is a prototype and the screenshot records a development build. This repository contains the patch and documentation.
