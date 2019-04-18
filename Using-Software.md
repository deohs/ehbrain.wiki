On Brain there are 3 distinct ways of running software: Environment Modules, Conda Environments, and "unmanaged software". Within these groupings, there are two types of software installs system-wide, and user/group. A system-wide install, is one available to every user of the cluster, and was installed by a system admin. In comparison, a user/group install, is an install that was performed by a user or group into their own directory.

## Environment Modules

Listing available Environment Modules (available software):

    module avail

Loading an environment (adding the application or library to your path):

    module load R/R-3.5.3

Unloading an environment (removing an application or library from your path):

    module unload R/R-3.5.3

Viewing an Environment Module's help information (not all environments contain help information):

    module help FishTaco/fishtaco-1.1.1

### Group or User Specific (Installed by a User or Group)

## Conda Environments

### System-wide (Installed by an Admin)

### Group or User Specific (Installed by a User or Group)

## Unmanaged Software