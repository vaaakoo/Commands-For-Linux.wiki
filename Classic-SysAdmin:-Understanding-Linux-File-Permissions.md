## Permission Groups
Each file and directory has three user based permission groups:

* **owner** – The Owner permissions apply only to the owner of the file or directory, they will not impact the actions of other users.
* **group** – The Group permissions apply only to the group that has been assigned to the file or directory, they will not affect the actions of other users.
* **all users** – The All Users permissions apply to all other users on the system, this is the permission group that you want to watch the most.

## Permission Types
Each file or directory has three basic permission types:

* **read** – The Read permission refers to a user’s capability to read the contents of the file.
* **write** – The Write permissions refer to a user’s capability to write or modify a file or directory.
* **execute** – The Execute permission impacts a user’s capability to execute a file or view the contents of a directory.

## Viewing the Permissions
* You can view the permissions by checking the file or directory permissions in your favorite terminal `ls -la` command while in the terminal and while working in the directory which contains the file or folder.

* The permission in the command line is displayed as: **_rwxrwxrwx 1 owner:group**
1. User rights/Permissions.
  1. The first character that I marked with an underscore is the special permission flag that can vary.
  2. The following set of three characters `rwx` is for the owner permissions.
  3. The second set of three characters `rwx` is for the Group permissions.
  4. The third set of three characters `rwx` is for the All Users permissions.
2. Following that grouping since the integer/number displays the number of hard links to the file.
3. The last piece is the Owner and Group assignment, formatted as Owner:Group.

## Modifying the Permissions

When in the command line, the permissions are edited by using the command `chmod`. You can assign the permissions explicitly or by using a binary reference as described below.

## Explicitly Defining Permissions

To explicitly define permissions, you will need to reference the Permission Group and Permission Types.

The Permission Groups used are:

* **u** – Owner
* **g** – Group
* **o** – Others
* **a** – All users

The potential Assignment Operators are + (plus) and – (minus); these are used to tell the system whether to add or remove the specific permissions.

The Permission Types that are used are:

* **r** – Read
* **w** – Write
* **x** – Execute

So for example, let’s say I have a file named file1 that currently has the permissions set to _rw_rw_rw, which means that the owner, group, and all users have read and write permission. Now we want to remove the read and write permissions from the all users group.

To make this modification, you would invoke the command: `chmod a-rw file1`

To add the permissions above, you would invoke the command: `chmod a+rw file1`

## Using Binary References to Set permissions
Now that you understand the permissions groups and types, this one should feel natural. To set the permission using binary references, you must first understand that the input is done by entering three integers/numbers.

A sample permission string would be `chmod 640 file1`, which means that the owner has read and write permissions, the group has read permissions, and all other user have no rights to the file.

The first number represents the Owner permission; the second represents the Group permissions; and the last number represents the permissions for all other users. The numbers are a binary representation of the `rwx` string.

* r = 4
* w = 2
* x = 1

You add the numbers to get the integer/number representing the permissions you wish to set. You will need to include the binary permissions for each of the three permission groups.

So to set a file to permissions on file1 to read `_rwxr_____`, you would enter `chmod 740 file1`.