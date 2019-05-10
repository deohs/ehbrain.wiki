## Creating a new NFS Share

**NOTE:** The following operations are performed on the head node or frontend.

1. Create a folder in /export

        mkdir /export/groups

2. Add an entry to /etc/auto.share

        groups deohs-brain.brain.local:/export/&

3. Sync auto.share with compute nodes

        rocks sync users

4. Restart autofs on all compute nodes

        rocks run host "service autofs restart"

## Creating a Group Folder

Each work group should be assigned a shared folder for storing common data and applications. For this example, we'll create a folder for the group "mesa".

1. Create the folder

        mkdir /export/groups/mesa

2. Set ownership to root, and the group

        chown root:mesa /export/groups/mesa

3. Set permissions to restrict access to the group. With the default behavior of new files, to have group ownership.

        chmod 2770 /export/groups/mesa

4. Finally, apply a POSIX ACL to set default permissions on files and directories.

        setfacl -d -m u::rwX,g::rwX,o::0 /export/groups/mesa
