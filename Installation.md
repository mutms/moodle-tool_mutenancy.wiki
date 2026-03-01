Muti-tenancy plugins cannot be installed directly from Moodle™ plugins database because core patching is required.

## Installation via git

1. Check out the latest LTS branch of Moodle 4.5.x
```shell
git clone -b MOODLE_405_STABLE https://github.com/moodle/moodle.git
cd moodle
```
2. Apply multi-tenancy patch
```shell
git remote add mutms https://github.com/mutms/patches.git
git fetch patches
git merge patches/patch/mutenancy/MOODLE_405_STABLE
```
3. Check out tool_multib plugin
```shell
git clone -b MOODLE_405_STABLE https://github.com/mutms/moodle-tool_mulib.git admin/tool/mulib
```
4. Check out tool_mutenancy plugin
```shell
git clone -b MOODLE_405_STABLE https://github.com/mutms/moodle-tool_mutenancy.git admin/tool/mutenancy
```
5. Continue [standard installation](https://docs.moodle.org/405/en/Installing_Moodle)

## Install preview of MuTMS suite

__MuTMS__ is a fully open and free Training Management System, a suite of plugins and patches for Moodle™ LMS.

Early [preview](https://github.com/mutms/mutms), which includes multi-tenancy and other plugins, is available on 
GitHub.
