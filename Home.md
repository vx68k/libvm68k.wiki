See the [README file][] and the [home page][] for more information about the libvm68k library.

[README file]: https://github.com/vx68k/libvm68k/blob/master/README.md
[home page]: https://www.vx68k.org/vx68k/libvm68k

# Status

This work is still in progress.

[![(Build status)](https://dev.azure.com/kazssym/Virtual%20X68000/_apis/build/status/vx68k.libvm68k?branchName=master)](https://dev.azure.com/kazssym/Virtual%20X68000/_build/latest?definitionId=1&branchName=master)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=vx68k_libvm68k&metric=alert_status)](https://sonarcloud.io/dashboard?id=vx68k_libvm68k)

# Requirements

  - A C/C++ compiler that supports the C++14 standard.

    Continuously test-built with g++ on Ubuntu 18.04 and clang++ on macOS Mojave.

# Goals

  - To provide efficient and clean emulator components of the M68000-family ISA, implemented in C++.
