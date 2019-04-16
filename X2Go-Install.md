While computing clusters are typically used for batch processing and command-line tasks, some users may prefer to use a graphical environment. To accommodate those use cases, X2Go can be installed on the head node. Once installed, if the user runs any X11 applications on a compute node, the UI will appear within their X2Go session.

1. Download X2Go, IceWM, and any dependencies

        yumdownloader --enablerepo=epel --destdir=/export/rocks/install/contrib/7.0/x86_64/RPMS/ x2goserver x2goserver-xsession x2goserver-common perl-X2Go-Server-DB sshfs pwgen x2goagent perl-File-BaseDir perl-X2Go-Server perl-X2Go-Log nxagent libXcompshad libNX_X11 libXcomp nx-libs
        yumdownloader --enablerepo=epel --destdir=/export/rocks/install/contrib/7.0/x86_64/RPMS/ icewm icewm-xdgmenu icewm-clearlooks pyxdg

2. Rebuild the local Rocks yum repository

        cd /export/rocks/install/
        rocks create distro

3. Install the packages on the head node

        yum clean all
        yum install x2goserver x2goserver-xsession
        yum install icewm icewm-xdgmenu icewm-clearlooks