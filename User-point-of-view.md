### Using autotools based packages

The basic steps to build an *autotools* based software component are:

1. Configuration
```bash
./configure
```
Will look at the available build environment, verify required dependencies, generate `Makefile`s and a `config.h`

2. Compilation
```bash
make
```
Actually builds the software component, using the generated Makefiles.

3. Installation
```bash
make install
```

Installs what has been built.

### What is configure doing?

![what configure does](autotools_does.png)

### Standard Makefile targets

`all`, builds everything. The default target.

`install`, installs everything that should be installed.

`install-strip`, same as `install`, but then strips debugging symbols

`uninstall`

`clean`, remove what was built

`distclean`, same as `clean`, but also removes the generated autotools files

`check`, run the test suite

`installcheck`, check the installation

`dist`, create a tarball

### Standard directory names

`prefix`, defaults to `/usr/local`
  + `exec-prefix`, defaults to `prefix`
    + `bindir`, for programs, defaults to `exec-prefix/bin`
    + `libdir`, for libraries, defaults to `exec-prefix/lib`

`includedir`, for headers, defaults to `prefix/include`

`datarootdir`, defaults to `prefix/share`
  + `datadir`, defaults to `datarootdir`
  + `mandir`, for man pages, defaults to `datarootdir/man`
  + `infodir`, for info documents, defaults to `datarootdir/info`

`sysconfdir`, for configuration files, defaults to `prefix/etc`

`--<option>` available for each of them
  + E.g: `./configure --prefix=~/sys/`

**References**:
- [Variables for Installation Directories](https://www.gnu.org/prep/standards/html_node/Directory-Variables.html#Directory-Variables)
- [The Uniform Naming Scheme](https://www.gnu.org/software/automake/manual/html_node/Uniform.html)

### Standard configuration variables

`CC`, C compiler command

`CFLAGS`, C compiler flags

`CXX`, C++ compiler command

`CXXFLAGS`, C++ compiler flags

`LDFLAGS`, linker flags

`CPPFLAGS`, C/C++ preprocessor flags

`and` many more, see `./configure --help`

E.g: `./configure CC=arm-linux-gcc`

### System types: build, host, target

*autotools* identify three **system types**:
- **build**, which is the system where the build takes place
- **host**, which is the system where the execution of the compiled code will take place
- **target**, which is the system for which the program will generate code. This is only used for compilers, assemblers, linkers, etc.

Corresponding `--build`, `--host` and `--target` configure options.
- They are all automatically guessed to the current machine by default
- `--build`, generally does not need to be changed
- `--host`, must be overridden to do cross-compilation
- `--target`, needs to be overridden if needed (to generate a cross-compiler, for example)

Arguments to these options are configuration names, also called *system tuples*

### Cross-compilation

By default, *autotools* will guess the **host** machine as being the current machine

To cross-compile, it must be overridden by passing the `--host` option with the appropriate *configuration name*

By default, *autotools* will try to use the cross-compilation tools that use the *configuration name* as their prefix.

If not, the variables `CC`, `CXX`, `LD`, `AR`, etc. can be used to point to the cross-compilation tools.

### Out of tree build

*autotools* support out of tree compilation by default

Consists in doing the build in a directory separate from the source directory

Allows to:
  - Build different configurations without having to rebuild from scratch each time.
  - Not clutter the source directory with build related files

To use out of tree compilation, simply run the configure script from another empty directory
  - This directory will become the build directory

### --prefix or DESTDIR ?
`--prefix` and `DESTDIR` are often misunderstood

`--prefix` is the location where the programs/libraries will be placed when executed on the host machine

`DESTDIR` is a way of temporarily diverting the installation to a different location.

For example, if you use `--prefix=/home/<foo>/sys/usr`, then binaries/libraries will look for icons in `/home/<foo>/sys/usr/share/icons`
  - Good for native installation in `/home/<foo>/sys`
  - **Bad** for cross-compilation where the binaries will ultimately be in `/usr`

**USE CASES**

- Native compilation, install system-wide in `/usr`
```bash
./configure --prefix=/usr
make
sudo make install
```

- Native compilation, install in a user-specific directory:
```
./configure --prefix=/home/<foo>/sys/
make
make install
```

- Cross-compilation, install in `/usr`, diverted to a temporary directory where the system for the target is built
```bash
./configure --prefix=/usr
make
make DESTDIR=/home/<foo>/target-rootfs/ install
```

### autotools: autoconf and automake

The `configure` script is a shell script generated from `configure.ac` by a program called `autoconf`
  - `configure.ac` used to be named `configure.in` but this name is now deprecated
  - Written in shell script, augmented with numerous *m4* macros

The `Makefile.in` are generated from `Makefile.am` files by a program called `automake`
  - Uses special `make` variables that are expanded in standard `make` constructs

Some auxilliary tools like `autoheader` or `aclocal` are also used
  - `autoheader` is responsible for generating the configuration header template, `config.h.in`

Generated files (`configure`, `Makefile.in`, `Makefile`) should not be modified.
  - Reading them is also very difficult. Read the real source instead!

### Overall organization

![autoreconf](autoreconf.png)

### Cache variables

Each test done by a `configure.ac` script is associated with a *cache variable*

The list of such variables and their values is visible in `config.log`:
```bash
## ---------------- ##
## Cache variables. ##
## ---------------- ##
ac_cv_build=x86_64-unknown-linux-gnu
ac_cv_c_compiler_gnu=yes
[...]
ac_cv_path_SED=/bin/sed
```

If the autodetected value is not correct for some reason, you can override any of these variables in the environment:
```bash
$ ac_cv_path_SED=/path/to/sed ./configure
```

This is sometimes useful when cross-compiling, since some tests are not always cross-compilation friendly.

### Distribution

In general:
  - When a software is published as a *tarball*, the `configure` script and `Makefile.in` files are already generated and part of the tarball.
  - When a software is published through *version control system*, only the real sources `configure.ac` and `Makefile.am` are available.

There are some exceptions (like tarballs not having pre-generated `configure/Makefile.in`)

Do NOT version control generated files!

### Regenerating autotools files: autoreconf

To generate all the files used by *autotools*, you could call `automake`, `autoconf`, `aclocal`, `autoheader`, etc. manually.
  - But it is not very easy and efficient.

A tool called `autoreconf` automates this process
  - Useful option: `-i` or `--install`, to ask `autoreconf` to copy missing auxiliary files

Always use `autoreconf`!
