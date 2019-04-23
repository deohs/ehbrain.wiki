User and group information is currently managed manually. In the future, this information will be imported from UW Groups, enabling Brain participants to manage their own group memberships. As for authentication, users are authenticated with their NetID Password via Kerberos, or SSH key (if configured).

## Users

### Adding a User Account

User creation uses the standard Linux useradd utility. It's preconfigured to create the home directory in the appropriate location.

    useradd jtyocum

### Removing a User Account

User deletion uses the standard Linux userdel utility. Before deleting the account, verify the user doesn't have any jobs or processes running on the cluster.

    userdel jtyocum

### Sync User Database to Nodes

Rocks nodes use a local user database for UID / GID lookups. This database must be synced after making changes to accounts.

    rocks sync users

## Groups

### Create a Group

Rocks uses the standard Linux groupadd command to create groups.

    groupadd awesome

### Delete a Group

Rocks uses the standard Linux groupdel command to delete groups.

    groupdel uncool

### Adding a User to a Group

Rocks uses the usermod utility to manage user attributes, including their group memberships. In the following example, you could replace "awesome", with a comma delimited list of groups to add the user to.

    usermod -a -G awesome jtyocum

### Sync Group Memberships to Nodes

Rocks stores group memberships locally, and must be synced across the cluster nodes after changes are made.

    rocks sync users