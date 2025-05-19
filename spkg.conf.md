# spkg.conf

## Paths

* **INSTALL_PATH** must be set within the /etc/spkg.conf to wherever you've placed the spkg/bin directory (default: /var/lib/spkg/bin)
  * If ran without copying over the spkg.conf file defaults will be used. But you should copy it over and make your own modifications.

* **PKG_ARCHIVE_DIR** path to where archives will be stored. (default: /var/lib/spkg/archive)

* **LOGDIR** path to where logs should be kept (default: /var/log/spkg)

* **LOGFILE** File name to use for log files. (default: %D-%n%v%r.log)
  > %c category<br/>
  > %d day<br/>
  > %D date (%Y%m%d)<br/>
  > %s Unix Timestamp<br/>
  > %n name<br/>
  > %Y year<br/>
  > %m month<br/>
  > %v version with revision

* **INSTALL_PATH** path to where spkg scripts are installed. (default: /var/lib/spkg/bin)

* **PKG_DB_DIR** path to build files. (default: /var/db/spkg)

* **PKG_CACHE** path to data pkg data files (default: /var/lib/spkg/data)

* **DISTFILES** path to download source and patch files (default: /var/lib/spkg/files)

* **PKG_WORLD** path to the world file, this file stores all explicitly installed packages. (default: /var/lib/spkg/world)

* **WORKDIR_BASE** path to where to build packages (default: /var/tmp/spkg)

***

## Build time options

**BUILD_USER** must be set to actual accounts or you can create a **spkg** user and use the default.
**_This user should have read/write access to the WORKDIR_BASE dir._**

**MAKEOPTS**: extra options to pass to make, such as -j<num> or -s to make commands silent.

**CFLAGS** **CXXFLAGS** **CPPFLAGS**: Compile time optimizations

**BUILD_ABI** sets which Library ABIs to build
Valid options are: 64, x32 and 32

**USE** Gentoo like enables and disables certain options within packages.

**BUILD_PACKAGE** (yes|no) If set to 'yes' will create an archive within **PKG_ARCHIVE_DIR**

**ENABLE_TESTS** (yes|no) Best to keep to 'no' and use --enable-tests on certain packages.

**INSTALL_DOCS** (yes|no) set to 'yes' to free up some extra space if you don't actually read/want any documentation
