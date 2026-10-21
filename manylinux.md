The QDK ships Python packages to PyPI with compiled binaries. Due to this, we need to ship a Python "wheel" for each supported platform.

There are many Linux distros out there, and each of these has also evolved over time. To support building a wheel for multiple Linux platforms, the "manylinux" specification was defined (see <https://peps.python.org/pep-0600/>). This is effectively a wheel naming convention to indicate which Linux platforms the wheel should work on, largely defined by the version of `glibc` that comes with the OS. 

A challenge when building and shipping software releases from within Microsoft is that due to secure supply chain requirements, the Linux versions available on the ADO build agents are typically all less than 5 years old. However, to build a Python wheel in a way that guarantees it will work on a version of `glibc`, you pretty much need to build the wheel on a Linux OS that has the targeted `glibc` version. A popular target for wheels is `glibc` version 2.28 (which maps to `manylinux_2_28` in the wheel name), which shipped with RHEL 8, Debian 10, Fedora 29, etc. around 2019. (RHEL has a 10-year support lifecycle, meaning RHEL 8 is supported until 2029). At the time of writing, packages such as numpy, scipy, matplotlib, etc. all support `manylinux_2_28`.

In order to build Python packages for older Linux versions on compliant ADO build agents, the build step of the pipeline can run inside a Linux container image with the targeted `glibc` version - such as RedHat's UBI8 image (see <https://developers.redhat.com/articles/ubi-faq>). This wiki page will outline how that is set up for the QDK.

## The infrastructure

As a best practice, an ADO build should try to avoid accessing "external" resources. As such, the artifacts needed for the build stage are stored on ADO and Azure resources that can be accessed with 'network isolation'. The below is a high-level overview.

- An "Azure Container Registry" (ACR) is created to host the container images
- A "Docker registry" service connection that has push and pull permissions to the above is added in ADO
- A new ADO pipeline is created so that the above images may be easily updated in an automated fashion.
- A base image of a Linux OS to use for the build stage is imported into the ACR (e.g. `UBI8`)
- A derived image (`qdk-base`) is created from `UBI8` via a Dockerfile to install the system packages needed (e.g. gcc, make, tar, etc.)
- Any artifacts beyond the base OS and system packages (and repo to be build) needed are imported as Universal Packages in an Azure Artifacts feed (such as the source for Python3.15 and LLVM20 in the case of the QDK).
- A further derived image (`qdk-build`) is created from `qdk-base` that includes the build tools needed for the QDK (e.g. Rust, Python3.15, LLVM20). These are sourced from the internal Azure Artifacts feeds outlined above.
- The "publish" pipeline is updated to run the Linux build task inside a container using the `qdk-build` image.

Note that once the `qdk-base` image above has been created, (and the necessary external artifacts imported as Azure Artifacts) the steps after that do not require access to any external resources. The build stage that runs inside the container is configured to use ADO feeds for packages needed at build time (e.g. from crates.io, PyPI, etc.)

At a high-level, the resources and data flow is shown in the diagram below.

<img width="899" height="437" alt="image" src="https://github.com/user-attachments/assets/0cdad685-f8c5-43fc-aa78-57ef9958fbed" />

## Examples

The Dockerfiles, container image pipeline, ACR tasks, etc. used by the QDK can be seen at <https://github.com/microsoft/qdk/tree/main/.ado/images>

Release pipeline updates to run the build phase for Linux platforms inside the container can be seen in the `.ado/release.yml` changes in the PR at <https://github.com/qir-alliance/pyqir/pull/375/changes> 

## Updating

RedHat regularly updates the UBI8 image and dnf packages with the latest security fixes. You can view the latest images and their tags at <https://catalog.redhat.com/en/software/containers/ubi8/ubi/5c359854d70cc534b3a3784e>. Follow the steps outlined in <https://github.com/microsoft/qdk/blob/main/.ado/images/README.md> to import the updated UBI8 image into ACR, and then run the ACR task to rebuild the `qdk-base` image from the `UBI8` image with the latest `dnf` packages installed.

The ADO pipeline defined by <https://github.com/microsoft/qdk/blob/main/.ado/images/README.md> builds the `qdk-build` image. Update any artifacts needed (e.g. import the latest Python source into Azure Artifacts and update the releveant `task: UniversalPackages@1` to use it), then run the pipeline pointing to the `qdk-base` image to use to create the new `qdk-build` image.

Note: Newly created `qdk-base` and `qdk-build` images are also tagged as `latest`. The pipeline will also default to using the `latest` tag, but a specific sha256 should be specified for optimal security.