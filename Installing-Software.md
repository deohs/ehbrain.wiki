A computing cluster is of limited value, without software. Being a shared environment, multiple versions of various applications may be required. In addition, users may need access to older software or library releases to rerun an analysis. To accommodate these needs, we'll utilize [Environment Modules](https://modules.readthedocs.io/), and [Conda Environments](https://docs.conda.io/projects/conda/en/latest/user-guide/concepts.html#conda-environments). One side benefit to these tools, is their ability to enable both admins and users to manage the software environment. In other words, both users and admins can create and load software environments.

## Environment Modules

As the name implies, an Environment Modules configures the environment variables such as PATH, JAVA_HOME, etc. for a specific software package. Multiple modules can be loaded at the same time, enabling access to multiple applications for use in a pipeline, script, etc.

### Installing Software as an Admin

Admins should install software in the cluster-wide shared location /share/apps/. For organizational purposes, software should be grouped by vendor, or other logical grouping. For example, R and RStudio would be installed within /share/apps/R/.

As for the actual install process, all software should be installed via the head node. For precompiled applications, simply unzip the application into a version specific directory. For example, /share/apps/HISAT2/hisat2-2.1.0/. For applications that must compiled, you will need to set a version specific install prefix in the configure script or Makefile. If the compiled software requires any additional libraries provided by another Module, be sure to load the Module during compiling, and make note of it.

## Conda Environments