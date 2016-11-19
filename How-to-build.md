# How to build

## Requirement
1. A C/C++ compiler that supports C++11 standards;
2. Boost 1.62 and above;
3. Boost build system;

## Configure
1. Copy build/boost.jam into $BOOST_BUILD/src/tools directory if not exist;
    The boost.jam is the toolset used to build programs that using pre-built boost libray, the file is distributed with BOOST source code under tools/build/src/contrib.
2. Edit/copy build/user-config.jam to your home directory, the file defines toolset (compiler and boost) for user, for Linux, you could use tool set 'gcc', for Mac, you could use 'darwin';
3. Edit boost-build.jam, to specify $BOOST_BUILD directory;

## Build
Goto src directory, issue 'b2' to build

## Build pass
   * Linux
   * Mac
