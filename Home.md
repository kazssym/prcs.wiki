# Restoring the Project Revision Control System

[![(Build status)](https://dev.azure.com/kazssym/PRCS%20Salvage/_apis/build/status/kazssym.prcs?branchName=master)](https://dev.azure.com/kazssym/PRCS%20Salvage/_build/latest?definitionId=4&branchName=master)

## Introduction

The [Project Revision Control System (PRCS)][PRCS] had been unmaintained for a
while to the point where we can no longer build it or run it due to its
dependencies on older software.

While writing a [repository converter][prcs2hg], the maintainer needs a working prcs
command to retrieve information from PRCS repositories.
That is why this work has been started.

[PRCS]: http://prcs.sourceforge.net/
[prcs2hg]: https://bitbucket.org/kazssym/prcs2hg

## Major issues

The major issues were as follows:

* It assumed [GNU RCS][RCS] 5.7 and did not work with any newer versions.
* It was written using classic C++ classes and methods that are no longer
  available.

[RCS]: http://www.gnu.org/software/rcs/