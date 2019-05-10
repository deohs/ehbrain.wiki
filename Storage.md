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

    mkdir /export/groups/X
    chown root:GROUPX /export/groups/X
    chmod 2770 /export/groups/X
    setfacl -d -m u::rwX,g::rwX,o::0 /export/groups/X