`cp` This is the command to copy (copy) directories and files. It can copy more than one file or directory.

## Copping 1 file
In my case, I have one directory. With 1 directory named `apple` and 1 file `index.php`

```bash
$ tree
.
├── apple
└── index.php

1 directory, 1 file

```
To copy (copy) the named file `index.php` into a directory named `apple` can be done by

```bash
$ cp index.php ./apple
```

Can use the command `tree` to view the results of copying files. The results are shown as follows.

```bash
$ tree
.
├── apple
│   └── index.php
└── index.php

1 directory, 2 files

```
<hr>

`mv` The or command `move` is used to move a file or directory. By moving from one directory to another.

## Moving 1 file

In my case, I need to move `index.php` from example directory into `apple` directory.

```bash
![Screenshot from 2022-09-25 02-11-30](https://user-images.githubusercontent.com/104096298/192120359-6a932da4-9225-4d64-a0cc-fd683a52183e.png)

$ tree
.
├── apple
└── index.php

1 directory, 1 file

```
So this can be done by typing the following command.

```bash
$ mv index.php ./apple

```
Then type the command `tree` to see the changes

![Screenshot from 2022-09-25 02-11-59](https://user-images.githubusercontent.com/104096298/192120401-4d6d92df-fedc-4f1b-99b3-e7dbfb6273d3.png)

<hr>

## Deleting files and directories

If you want to delete file, you need `rm` and for directories `rmdir` 

To delete a directory containing data inside, the command cannot be used `rmdir` normally, as shown in the following example.

```bash
$ rmdir apple
rmdir: failed to remove 'apple': Directory not empty
```

- In the above example, tested with deleting directories. `apple` which contains information that is both a file and a directory inside, The end result is that the directory deletion is not allowed.`apple`
- Therefore, to delete a directory with data inside it, you must use the option (option) as shown in the following example.

```bash
$ rm -vrf apple
removed 'apple/index.php'
removed 'apple/one-folder/index.html'
removed directory 'apple/one-folder'
removed directory 'apple'
```

In the example above, the option to use is `-vrf` which has the following meaning

- `v` means `verbose` to describe or show what the system has done, for example removed `'apple/index.php'` the system has deleted a file named `apple/index.php`
- `r` is `recursive` means to delete files and subdirectories within the directory you want to delete.
- `f` means `force` to undelete files that do not appear.

Finally, type the command `tree` to see the results obtained by running the command `rm -vrf`

``bash
$ tree
.

0 directories, 0 files
```
All files are deleted