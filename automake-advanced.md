### Subdirectories

A project is often organized with multiple directories

`automake` offers two options to support this:
  - **recursive make**, where a sub-call to `make` is made for sub-directories, and each directory has its own `Makefile.am`
  - **non-recursive make**, where there is a single `Makefile.am`, building everything

**recursive make** used to be the norm, but has significant drawbacks
  - Performance for parallel building
  - Recursive make considered **harmful**, http://aegis.sourceforge.net/auug97.pdf

**non-recursive make** is more and more commonly used in modern projects
  - If the `Makefile.am` grows too large, one can use `include` to split it.

### Recursive make

The `SUBDIRS` variable in a `Makefile.am` indicates the sub-directories that contain other `Makefile.am`

In `configure.ac`:
```m4
AC_CONFIG_FILES([Makefile src/Makefile])
```

In `Makefile.am`
```make
SUBDIRS = src
```

In `src/Makefile.am`
```m4
bin_PROGRAMS = hello
hello_SOURCES = main.c
```

### Non-recursive make

The `AM_INIT_AUTOMAKE` macro accepts a `subdir-objects` argument

If specified, allows a `Makefile.am` to reference code in another directory 

In `configure.ac`
```m4
AM_INIT_AUTOMAKE([subdir-objects])
AC_CONFIG_FILES([Makefile])
```

In `Makefile.am`
```make
bin_PROGRAMS = hello
hello_SOURCES = src/main.c
```

### automake conditionals
In order to use a conditional in a `Makefile.am`, it must be defined in the `configure.ac` script.

Done using the `AM_CONDITIONAL(conditional, condition)` macro 

In `configure.ac`
```bash
AM_CONDITIONAL([DEBUG], [test "${debug}" = "true"])
```

In `Makefile.am`:
```make
if DEBUG
...
else
...
endif
```

**Usage**:

You cannot use conditionals inside a variable definition

> Non-working example
```make
bin_PROGRAMS = \
        bar \
if DEBUG
        baz \
endif
        foobar
```

You should instead use an intermediate variable 

> Working example 
```make
if DEBUG
DEBUG_PROGS = baz
endif 

bin_PROGRAMS = \
bar \
$(DEBUG_PROGS) \
foobar 
```

Or the `+=` assigment sign 
> Working example
```make
bin_PROGRAMS = \
bar \
foobar

if DEBUG
bin_PROGRAMS += baz
endif
```


### Building shared libraries

Building shared libraries is very different between Unix variants

A specific tool, called `libtool`, was created to abstract away the differences between platforms.

Concept called *libtool libraries*, using the `.la` suffix

A libtool library can designate a static library, a shared library, or both.
  - `--{enable,disable}-{static,shared}` to select

Libtool libraries declared using the `LTLIBRARIES` primary in a `Makefile.am`

Typically used in conjunction with the `HEADERS` primary to install public headers.

`configure.ac` must call the `LT_PREREQ` and `LT_INIT` macros

**Example**:

> configure.ac
```m4
[...]
LT_PREREQ([2.4])
LT_INIT
[...]
```

> Makefile.am
```make
bin_PROGRAMS = hello
hello_SOURCES = src/main.c

lib_LTLIBRARIES = libmyhello.la
libmyhello_la_SOURCES = lib/core.c
include_HEADERS = lib/myhello.h
```

### Libtool versioning

Needed to support changes in the library interface

Each system handles library versioning differently

`libtool` does not use the traditional `<major>.<minor>.<revision>`

It uses a more abstract representation, converted differently depending on the system on which you're building.

`libtool` representation is `<current>:<revision>:<age>`
  - `current` is the interface number, incremented whenever the public interface changes
  - `revision` is incremented whenever the library source code is changed
  - `age` is incremented when new functions are added, reset to 0 when functions are removed

Defined using `-version-info <current>:<revision>:<age>` in `<product>_LDFLAGS`

### Global automake variables

Variables that you can define in `Makefile.am`
  - Apply to the current `Makefile.am`
  - Affect all products described in the current `Makefile.am`

`AM_CPPFLAGS`, default pre-processor flags

`AM_CFLAGS`, default compiler flags

`AM_LDFLAGS`, default linker flags

`LDADD`, libraries not detected by **configure** that we should link with

Do not set `CPPFLAGS`, `CFLAGS` and `LDFLAGS`, so that they can be passed in the environment by users

**Example**
```make
LDADD = $(top_builddir)/glib/libglib-2.0.la
AM_CPPFLAGS = $(gmodule_INCLUDES) $(GLIB_DEBUG_FLAGS)
AM_CFLAGS = -g
```

### Per product variables
`<product>_SOURCES`, list of source files

`<product>_LDADD`, libraries to link with

`<product>_CPPFLAGS`, pre-processor flags, overrides `AM_CPPFLAGS`

`<product>_CFLAGS`, compiler flags, overrides `AM_CFLAGS`

`<product>_LDFLAGS`, linker flags, overrides `AM_LDFLAGS`

**Example**
```make
LDADD = $(top_builddir)/glib/libglib-2.0.la
module_test_LDADD = $(top_builddir)/gmodule/libgmodule-2.0.la $(LDADD)
module_test_LDFLAGS = $(G_MODULE_LDFLAGS)
slice_threadinit_LDADD = $(top_builddir)/gthread/libgthread-2.0.la $(LDADD)
```

### Useful variables

Autoconf provides several variables that can be useful in your `Makefile.am`:
  - `top_srcdir`, the relative path to the top of the source tree
  - `srcdir`, the relative path to the directory that contains the current `Makefile`
  - `top_builddir`, the relative path to the top of the build tree
  - `builddir`, the current directory
  - `abs_top_srcdir`, `abs_srcdir`, `abs_top_builddir`, `abs_builddir`, absolute variants of the previous variables

Example usage: library code in `lib/`, header files in `include/`:

> lib/Makefile.am
```make
lib_LTLIBRARIES = libhello.la
libhello_la_SOURCES = ...
libhello_la_CPPFLAGS = -I$(top_srcdir)/include
```

### Silent rules

By default, *automake* generate Makefiles that displays the full compilation commands

Using the `AM_SILENT_RULES`, you can get a slimmer build output

By default, the output remains verbose, but can be silenced by passing the `V=0` variable.

If `AM_SILENT_RULES([yes])` is used, the output is quiet by default, and verbose if `V=1` is passed.

```bash
$ make
CC
lib/core.lo
CCLD
libmyhello.la
CC
src/main.o
CCLD
hello
$ make V=1
[...]
libtool: link: (cd ".libs" && rm -f "libmyhello.so.0" && ln -s "libmyhello.so.0.0.0" ...
libtool: link: (cd ".libs" && rm -f "libmyhello.so" && ln -s "libmyhello.so.0.0.0" ...
libtool: link: ar cru .libs/libmyhello.a lib/core.o
libtool: link: ranlib .libs/libmyhello.a
[...]
```

### make dist

`make dist` generates a tarball to release the software

All files listed in `_SOURCES` variables are automatically included, as well as the necessary *autotools* files

Additional files can be added to the distribution using the `EXTRA_DIST` variable in `Makefile.am`:

> Makefile.am
```make
# These files are used in the preparation of a release
EXTRA_DIST += \
PrepareRelease \
CheckMan \
CleanTxt \
[...]
```

Distribution can also be controlled using the `dist` and `nodist` *automake* product modifiers:

> Makefile.am
```make
nodist_include_HEADERS += pcrecpparg.h
dist_doc_DATA = doc/pcre.txt
```

### Macro directory

By default, all the third-party *autoconf* macros get copied into the (very large) `aclocal.m4` file.

It is possible to get some of the third-party macros copied to individiual files in a separate directory, which is nicer.

Directory declared using `AC_CONFIG_MACRO_DIR`, generally named `m4` by convention:

> configure.ac
```m4
AC_CONFIG_MACRO_DIR([m4])
```

The `ACLOCAL_AMFLAGS` in `Makefile.am` should also be adjusted:

> Makefile.am
```make
ACLOCAL_AMFLAGS = -I m4
```

For now, mainly used by `libtool` for its own *m4* macros.

### Auxiliary directory

The *auxiliary files* generated by *autotools* such as `compile`, `config.guess`, `config.sub`, `depcomp`, etc. are by default in the main directory of the source tree.

This clutters the main directory with lots of files, which may not be very pleasant.

`AC_CONFIG_AUX_DIR` allows to customize where these files are generated:

> configure.ac
```m4
AC_CONFIG_AUX_DIR([build-aux])
```

One condition: it must be placed before the calls to `AM_INIT_AUTOMAKE` and `LT_INIT`





