# Debian Release Process
## Generage GPG Key (Skip if already done)

1. Generate key: `gpg --gen-key`  
**Output**:
   ```
   pub   2066R/D8FC66D2 2017-01-15
         Key fingerprint = 27E0 7815 B47C 0397 90D5  8589 27D9 A27B F3F9 6058
   uid   Levi Armstrong <levi.armstrong@gmail.com>
   sub   2066R/D8FC66D2 2017-01-15
   ```

1. Publish key: `gpg --send-keys --keyserver keyserver.ubuntu.com D8FC66D2`
1. Add the key to your launchpad.net account.


## Install git-buildpackage (Skip if already done)

`sudo apt-get install git-buildpackage`

## Create debian folder

There is a tool called [bool-generate](https://gist.github.com/awesomebytes/196eab972a94dd8fcdd69adfe3bd1152) which works for both ros and non-ros package to generate the debian folder. It does require a package.xml for both ros and non-ros packages to work.

ROS Package: `bloom-generate rosdebian --os-name ubuntu --os-version trusty --ros-distro indigo`

Non-ROS Packages: `bloom-generate debian --os-name ubuntu --os-version trusty`

Note: You will need to go through and clean up the control, changelog and rules file but it should be minimal.

## Build with clean environment using pbuilder
1. Create pbuilder file.
   ```
   gedit ~/.pbuilderrc
   ```

1. Add the following to the above file then save and close.
   ```
   export DEB_BUILD_OPTIONS="parallel=$(nproc)"
   COMPONENTS="main universe multiverse restricted"
   OTHERMIRROR="deb http://us.archive.ubuntu.com/ubuntu/ <DIST>-updates main universe multiverse restricted|deb http://security.ubuntu.com/ubuntu <DIST>-security main universe multiverse restricted|deb http://ppa.launchpad.net/levi-armstrong/qt-libraries-<DIST>/ubuntu <DIST> main|deb http://ppa.launchpad.net/levi-armstrong/ppa/ubuntu <DIST> main"
    ```

1. Create the base chroot.
   ```
   DIST=<DIST> ARCH=<ARCH> git-pbuilder create --override-config
   ```

1. Add ppa key
   ```
   DIST=<DIST> ARCH=<ARCH> git-pbuilder login --save-after-login
   apt-key adv --keyserver pgp.mit.edu --recv-keys 8A981288
   exit
   ```
1. Update pbuilder environment
   ```
   DIST=<DIST> ARCH=<ARCH> git-pbuilder update --override-config
   ```

1. Build Package
   ```
   gbp buildpackage --git-pbuilder --git-dist=<DIST> --git-arch=<ARCH> --git-pbuilder-options="--debbuildopts "-i -I -j4""
   ```

## Importing existing debian (optional)
This method should be used if you leveraging an already released package and you want to make minor changes.
1. If a repository exists, clone it and navigate into the repository directory.
1. Download the three files from launchpad.net with the extensions: orig.tar.xz, debian.tar.xz, and .dsc into the repository directory.
1. Execute the command below.

   `gbp import-dsc --pristine-tar <Change Name>.dsc`

1. Then make sure to move the files: orig.tar.xz, debian.tar.xz, and .dsc to the build-area folder.
1. If a gbp.config file does not exist in the debian folder, then create one as shown below. If one exist you may need to edit the branch information and version template.
   ```
   [DEFAULT]
   debian-branch = debian/v7.1.1
   upstream-branch = master
   pristine-tar = false

   [buildpackage]
   pristine-tar = false
   upstream-tag = v%(version)s
   debian-branch = debian/v7.1.1
   upstream-branch = master
   export-dir  = ../build-area/

   ```

1. Then make necessary changes and commit them, then proceed to the next step.
1. Perform a build test `gbp buildpackage`
1. Create a source package to upload to launchpad.net `gbp buildpackage -S`
1. Push source package to launchpad.net `dput ppa:levi-armstrong/ppa <source.changes>`

## Update change log

`gbp dch --since=committish`

Note: Commit used is from the last tag. Also,clean up the change log after generation.

## Commit changes made to change log
```
git add -u
git commit -m "Update change log"
```

## Perform a build test

`gbp buildpackage`

### Quick Rebuild

Sometimes it may fail at different stages(configure, build, install, etc) and to prevent from going through preceeding statge, you can just make changes for the failed stage and rerun that stage by following the process below.

1. First navigate to the `build-area/<package-name>`.
1. Makes edits to the files in the debian directory located in this directory.
1. Run a given state with `fakeroot debian/rules <stage>` replace `<stage>` with configure, build, install, etc.
1. After the issues has been solved port the changes to the debian directory to your repositories debian directory.

## Create a source package to upload to launchpad.net

`gbp buildpackage -S`

## Push source package to launchpad.net

`dput ppa:levi-armstrong/ppa <source.changes>`

