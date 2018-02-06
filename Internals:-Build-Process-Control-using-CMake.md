This project aims at creating a modern build control: no more `Makefile`s. No more piecing together various build options and worrying about escaping spaces and special character. 

The central idea is the following:

- Specify targets as dependencies
- For each target, declare what its dependents need to include to properly handle this target.
- Use automatic tool to generate flags (e.g. `-I`s and `-l`s) automatically based on the dependency graph.

The tool of choice and CMake. Some important links to help understand how this is done are listed as follows:

- [CMake Dependencies Done Right](https://floooh.github.io/2016/01/12/cmake-dependency-juggling.html)
- [Modern CMake with target_link_libraries](https://schneide.wordpress.com/2016/04/08/modern-cmake-with-target_link_libraries/)
- [The Ultimate Guide to Modern CMake](https://rix0r.nl/blog/2015/08/13/cmake-guide/)
- [CMake by Example](https://mirkokiefer.com/cmake-by-example-f95eb47d45b1)

The first 2 links should give a general idea on what this is about and what types of tool that instruments the process, and the last 2 contains examples to show you how this is used in practice.