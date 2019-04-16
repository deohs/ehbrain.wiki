Rocks has integrated support for customizing the settings applied to a node during installation (deployment). Customization can include something as simple as installing additional packages, to creating custom partitions. The important thing to keep in mind is, the customization is only applied during install. If you modify the settings, the node must be reinstalled for the changes to take effect.

For computing nodes, the configuration can be customized by editing /export/rocks/install/site-profiles/7.0/nodes/extend-compute.xml. If the file doesn't exist, copy skeleton.xml to extend-compute.xml.

Once you have completed the customization, the changes must be incorporated into the local Rocks distribution.

    cd /export/rocks/install/
    rocks create distro