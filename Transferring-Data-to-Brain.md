Brain's storage system isn't intended for long-term storage of data. As a result, you will need to copy your data and code to Brain, and then copy any results from Brain to some other long-term storage system. In addition, Brain's storage system is not backed up. Thus, Brain must not be the sole storage location of any data you wish to keep.

## SFTP

SFTP will likely be your most common method of data transfer. Using SFTP, you can easily transfer data to/from other DEOHS systems to the cluster. In general, there are two main ways you can perform the transfer. The first being to initiate the transfer using a SFTP client installed on the cluster, with the second being an SFTP client on your DEOHS desktop (or laptop).

### Cluster Initiated

When establishing an SFTP session from the cluster, it's best to do so from the head node. This offer the best performance when accessing files on the cluster's storage system. For SFTP connections, you can use the builtin "sftp" command line client. Here's how:

Connecting to a remote host:

    sftp USERNAME@HOST

Change remote directory (change which directory you are in on the remote host):

    cd /go/to/dir

Change local directory (change which directory you are in on Brain):

    lcd /go/to/dir

Download the file:

    get file.txt

Download a directory (recursive download):

    get -r dir_i_want

Upload a file:

    put file.txt

Upload a directory (recursive upload):

    put -r dir_i_want

Exit the SFTP session:

    quit

### Desktop (or Laptop) Initiated

Using the SFTP client of your choice (we typically install FileZilla or CyberDuck), you'll want to establish an SFTP connection to brain. Most desktop SFTP clients work the same, with a simple drag and drop interface, much like Windows Explorer. You'll find the connection settings below:

* Protocol: SFTP
* Host (or Server): brain.deohs.washington.edu
* Port: 22
* Username: UW NetID
* Password: UW NetID Password

Below are some tutorials / guides for common desktop SFTP clients:

* [FileZilla Tutorial](https://wiki.filezilla-project.org/FileZilla_Client_Tutorial_(en))
* [Cyberduck Quick Reference](https://trac.cyberduck.io/raw-attachment/wiki/help/en/Cyberduck%20Quick%20Reference.pdf)
* [WinSCP Quick Start Guide](https://winscp.net/eng/docs/getting_started)

## Aspera

The Aspera Desktop Client is installed on the cluster's head node or frontend. The client supports both graphical and command-line modes of operation. However, the graphical mode is the primary mode of operation. For the graphical mode, you'll need to establish an X2Go session with the cluster head node. Once connected, open a Terminal window, and run the following:

    asperascp

Since Aspera offers many options for transfers, please review the [user's manual](http://download.asperasoft.com/download/docs/entsrv/3.9.1/client_admin_linux/webhelp/index.html#dita/aspera_user_interface.html) for further details.

While the Desktop Client's command-line mode may lack some features, it may meet your data transfer needs. Please see the CLI section of the manual for a description of features, and how to initiate a transfer.

* [ASCP](http://download.asperasoft.com/download/docs/entsrv/3.9.1/client_admin_linux/webhelp/index.html#dita/ascp_2.html)
* [ASCP4](http://download.asperasoft.com/download/docs/entsrv/3.9.1/client_admin_linux/webhelp/index.html#dita-a4/a4_container.html)