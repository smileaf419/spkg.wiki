A Build file is quite simply a structured script which has functions/methods which are triggered at various stages of the fetch, unpack, patch, configure, compile, test, install, post install and uninstall steps.
Most should be self explanatory and most also have defaults which should work for the majority of packages.
At minimum a `SRC_URI` variable needs to be set.
A basic `template.build` file may be found in `spkg-tools`

## Environment Variables
These are auto-set by spkg and should ***never*** be modified within build files.
* `PKG` - `PKG_CAT/PKG_NAME-PKG_VR`
* `PKG_BLD` - location of the build file
* `PKG_CAT` - package categeory
* `PKG_NAME` - package name
* `PKG_VER` - package version
* `PKG_REV` - package revision
* `PKG_VR` - package version-revision (ex: 1.0-r1)
* `PKG_NVR` - package name-version-revision (ex: package-1.0-r1)
* `BUILD_PATH` - defaults to `WORKDIR_BASE/PKG_NAME`
* `D` - Install Destination this is where we’ll be snapshotting which files are installed and creating the archive of.
* `O_VER` - current installed version.
* `PKG_FLAGS` - example: `PKG_CAT/PKG_NAME[PKG_FLAGS,LIST]` currently being used within the bootstrap sets to enable special behavior. See `spkg-sets/bootstrap` for a better example.
* `ENABLE_TESTS` - [ 0 | 1 ] if set to 1 we will be running `src_test`; `src_compile`
* `WORKDIR_BASE` - directory where all packages are built.
* `ROOT` - directory to install the files within. (Default: `/`)
* `VERIFY_SIG` - [ 0 | 1 ] if set to 1, spkg will attempt to verify a PGP signature (code currently disabled)
* `LENTRY` - A fully qualified list entry. Example: =category/package-1.0-r1:0[flag]

## Variables
* `HOMEPAGE` - Homepage of the package
* `DESCRIPTION` - A brief description of what the package is
* `LICENSE` - All known licenses found within the package.
* `SRC_URI` - an array of URLs of source files, only the 1st in the list will be automatically unpacked by default
* `PATCHES` - An array of URLs of `.patch` or `.diff` files to be applied to the source
* `DEPS` - a list of `PKG_CAT/PKG_NAME` pairs which are dynamically linked to the package, devs may auto-add these via the `—-buildbdeps` option.
* `BDEPS` - A list of Building dependencies required to be installed at compile time
* `RDEPS` - A list of Runtime dependencies not required at build-time, but required to be installed to run the package.
* `BUILD_SEPERATE_DIR` - Set to `yes` or `no` (default `no`)
* `B` - The directory to cd into after an unpack is done.
* `TEST` - used as `make $TEST` most often packages use `make check` to test, but some also use `make test` use this to configure how `src_test` is ran. (default: `check`)

## Helper Methods
These are supplied to help customize a build
* `setBuildENV(configure-tool, compile-tool)`: explained below
* `unpack` - handles .tar.*, .tgz and .zip extensions.
* `die` - Print an error message and end.
* `inform` - Prints an information message now, and adds it to `/tmp/inform.log` which will be outputted again at the end when spkg is done.
* `spatch` - handles gz, xz and bz2 compressed patches using `-Np1` options. Accepts an optional set of options: spatch /patch/file -options
* `spatches` - Allows selecting a directory or a tar archive.
* `filter-flags` - removes options from `CFLAGS` `CXXFLAGS` and `CPPFLAGS`.
* `append-ldflags` - Adds flags to `LDFLAGS`
* `append-cflags` - Adds flags to `CFLAGS`
* `append-cxxflags` - Adds flags to `CXXFLAGS`
* `append-cppflags` - Adds flags to `CPPFLAGS`
* `Installed-getPkg` `DB-getPkg` - takes a LENTRY or lesser qualified. Returns a list of matching packages in a PKG_CAT/PKG_NAME/PKG_VR/PKG_SLOT/PKG_FLAGS form.
* `Installed-getPkgList` `DB-getPkgList` - Returns a list of matching .build files
* `filterArch` - takes a list from *-getPkgList and returns matching files
* `filterSlot` - takes a list from *-getPkgList and returns matching files
* `getData` - Accepts a *-getPkg and a position. Returns the data within the position.
> * `getCategory` - accepts a *-getPkg, returns the category.
> * `getName` - accepts a *-getPkg, returns the Package Name.
> * `getVersion` - accepts a *-getPkg, returns the Version.
> * `getVerRev` - accepts a *-getPkg, returns the Version with revision (if set)
> * `getRevision` - accepts a *-getPkg, returns the Revision, or 0 not not set.
> * `getSlot` - accepts a *-getPkg, returns the Slot.
> * `getFlags` - accepts a *-getPkg, returns the Flags.
* `getMajorVer` - ex: 1.2.3 would return 1
* `getMinorVer` - ex: 1.2.3 would return 2
* `getMicroVer` - ex: 1.2.3 would return 3
* `use-enable` - returns true if the flag is found within the `USE` flag.
* `pkg-has-flag` - returns true if the flag is found within `PKG_FLAGS`
* `checkinlist(variable-to-check, what-to-check)` - useful to check a space separated list for an option.
* `checkKernelConfig(CONFIG, ENABLED[0|1], OUTPUT_DIALOG)` - Kernel Config option, If the option needs to be enabled as either M or Y, the dialog to output. Checks `/proc/config.gz` and `/usr/src/linux/.config`
* `addUser` checks for a user within `/etc/passwd` if not found `useradd` is called, otherwise if it is found a `usermod` is called.
* `addGroup` checks for a group within `/etc/group` if not found `groupadd is called, otherwise if it is found a `groupmod` is called.
* `delUser` calls `userdel` if the user exists within `/etc/passwd`
* `delGroup` calls `groupdel` if the group exists within `/etc/group`
* `version_gt(X, Y)` uses `sort` to determine if X > Y
* `version_le(X, Y)` uses `sort` to determine if X < Y
* `version_lt(X, Y)` uses `sort` to determine if X <= Y
* `version_ge(X, Y)` uses `sort` to determine if X >= Y
* `install-init.d` calls `src_install install-PKG` of `sys-boot/blfs-bootscripts` which allows you to add init.d scripts found within the blfs bootscripts archive via: `install-init.d PKG` 

## Method overrides
These methods maybe overridden to customize behaviors.
* `src_unpack` - Allows you to customize how a package is unpacked if the default `unpack` is insufficient.
* `src_prepare` - Allows you to override how a package is prepared prior to a `src_configure`. `prepare_default` runs `src_unpack`; `src_patch`
* `src_patch` - Allows you to override how a package is patched. Useful for unpacking patch archives, and selecting a few from it, or accommodating spatches/spatch flaws of not being able to handle -p# other than 1.
* `src_configure` - Allows you to override how a package is configured. `configure_default` can be ran within to run configuration commands in addition to the default
* `src_compile` - Allows you to override how a package is compiled. `compile_default` maybe ran with any switches you’d like to pass to ‘make’ or ‘ninja’
* `src_test` - Allows you to override how a package is tested. `test_default` maybe ran in addition to any extra test commands.
* `src_install` - Allows you to override how a package is installed. `install_default` maybe ran with any switches you’d like to pass to a `make install` or `ninja install`
* `post_install` - Allows you to add commands to be ran after installation.
* `src_uninstall` - Allows you to add commands to be ran before an explicit uninstall (not ran during an upgrade)
* `src_post_uninstall` - Allows you to add commands to be ran after an explicit uninstall (not ran during an upgrade)
* `bootstrap` - default calls `configure_default; compile_default; install_default`. This method is called from bootstrap_default

## *_default methods
### configure_default
* Default host targets set to:
`HOST_TGT : x86_64-pc-linux-gnu`
`HOST_TGT32 : i686-pc-linux-gnu`
`HOST_TGTx32 : x86_64-pc-linux-gnux32`
> None are currently set within any configure-tool. Each are available to be overridden.
* If `BUILD_SEPERATE_DIR` is set to yes a `build` directory is created and appropriate paths are altered within `configure`, `meson` and `cmake`
* additional configure switches maybe passed directly to `configure_default`
> A default list of CONF_FLAGS maybe found below.
### compile_default
* `MAKEOPTS` from `/etc/spkg.conf` is passed to `make`
* Additional compile switches maybe passed directly to `compile_default`
### test_default
* `make MAKEOPTS $@ TEST` is ran where `MAKEOPTS` is from `/etc/spkg.conf` and TEST has a default of `check`
* `ninja test` is ran where the Build ENV’s compile-tool is set to `ninja`
### install_default
* `make DESTDIR=“D/ROOT” $@ install` is ran when Build ENV set to `make`
* `DESTDIR=“D/ROOT” ninja install` is ran when Build ENV set to `ninja`
### bootstrap_default
* `umask 022; set +h`
* A `HOST_TGT` `HOST_TGT32` `HOST_TGTX32` are set to use a *-leaf-linux-gnu.
* `PATH is set to include ROOT/tools/bin in the front.
* CONFIG_SITE is set to ROOT/usr/share/config.site
* then a `bootstrap` is called.

## Build ENV
`setBuildENV(configure-tool, compile-tool)` sets up a default build environment.
### configure-tool
`CONF_FLAGS` maybe used to override the defaults switches while still preserving the rest of the defaults.
* auto - runs `configure` with `—-prefix=/usr —-disable-static —-enable-shared —-docdir=/usr/share/doc/PKG_NVR`
** while bootstrapping it adds `—-host=HOST_TGT`
* cmake - runs `cmake -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_DOCDIR=/usr/share/doc/PKG_NVR`
* meson - runs `meson setup —-prefix=/usr —-buildtype=release`
### compile-tool
* make - runs `make MAKEOPTS`
* ninja - runs `ninja`