
Basic commands used to check files in the Linux operating system. And users will need to use it regularly, including `pwd`, `cd` and `ls`

## Pwd
* _This command is used to display the path address of the current directory or working directory;_

* _The command `pwd` is shown as the following example;_


```bash
$ pwd
/home/vaktonik/Desktop/projects/DevJobs
```

* _The output of the command `pwd` above shows the address (path) of the current directory. Which from the example current directory is `DevJobs` which at `/home/vaktonik/Desktop/projects/`_

* _If you want to change the address from the current directory to another directory, you can use the command `cd` to help in changing the address_

![Screenshot from 2022-09-25 01-01-38](https://user-images.githubusercontent.com/104096298/192118723-ef180cef-ab1c-433a-b8f9-becc5909b610.png)

## cd & ls

* `cd` This command is used to change the location of a directory (change directory).
* `ls` is a command to view a list of files and directories.
* To test this can be done by opening a terminal if it's Linux. **ubuntu** can use key `ctrl+alt+t` to open the terminal But when opening the terminal, the system will be running in the home directory (home directory) can be checked by typing the command `pwd`

```bash
$ pwd
/home/vaktonik
```

* For example, the home directory is `/home/vaktonik` the `vaktonik` of the user logged in to the system, so if a different username is used to log in, the home directory name will change with the user name.

* Then if you want to go to the directory `Desktop` This can be done using the command `cd` An example is shown as follows.

```bash
$ cd Desktop
$ ~/desktop
```
- then use the command `ls -la` to check the directory

![Screenshot from 2022-09-25 14-59-42](https://user-images.githubusercontent.com/104096298/192140158-13d2418a-9966-4a94-bf13-73e976bcc307.png)

* In the example above, the command `ls -la` will display `permission` the files and directories, nothing that, for `permission` example, `drwxrwxr-x` if there are characters `d` appears in front of an example `drwxrwxr-x` show that it is a directory but if there is no such `-rw-rw-r--` show it as a file
* From the above example, when observing the data `drwxrwxr-x 3 vaktonik vaktonik 4,0K სექ 21 16:22 .drush` is a directory, so you can go to the directory to view the contents of this directory. (The information shown above will vary. Depending on the data in the test machine)
* can access the directory `.drush` typing the following command.

```bash
drwxrwxr-x  3 vaktonik vaktonik 4,0K სექ 21 16:22 .drush
```