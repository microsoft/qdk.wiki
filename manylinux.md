The QDK ships Python packages (wheels) to PyPI with compiled binaries. Due to this, we need to ship a wheel for each supported platform.

There are many Linux distros out there, and each of these has also evolved over time. To support building a "wheel" to support multiple Linux platforms, the "manylinux" specification was defined (see <https://peps.python.org/pep-0600/>). This is effectively a wheel naming strategy to indicate which Linux platforms the wheel should work on, largely defined by the version of `glibc` that comes with the OS. 

A challenge when building and shipping 'official' from within Microsoft is that due to "secure supply chain" requirements, the Linux versions available on the build agents are typically all less than 5 years old. However, to build a Python wheel in a way that guarantees it will work on a version of `glibc`, you pretty much need to build the wheel on a Linux OS that has that `glibc` version. A popular target for wheels is `glibc` version 2.28 (which maps to `manylinux_2_28`), which shipped with RHEL 8, Debian 10, Fedora 29, etc. around 2019. At the time of writing, packages such as numpy, scipy, matplotlib, etc. all support `manylinux_2_28`.

In order to build Python packages for `manylinux_2_28` on compliant ADO build agents, the build step of the pipeline can run inside a Linux container image. This wiki page will outline how that is set up for the QDK.

