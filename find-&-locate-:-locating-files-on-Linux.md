Searching for a file in Linux can be both commands `find` and commands, `locate` but both commands have many subtleties to choose from.

## order `find`

`find` is a command used to search for information on Linux. Can type command `find` to find information, as in the following example.

```bash
$ find
.
./index3.php
./index3.js
./html
./html/index3.html
./html/index2.html
./index3.css
./index.html

```
## Searching by name

To search for a file or directory by name, you can do so by using the `-name` The results are shown as follows.

```bash
$ find -name index2.html
./html/index2.html

```
## Searching for information in conjunction with `wildcard`

Searching can be done from both files and directories. You can also use markers `wildcard` such as * and ? in searches.
- Start by typing the command `tree` to check the information in the current directory

![Screenshot from 2022-09-25 03-16-17](https://user-images.githubusercontent.com/104096298/192121894-552d2fb7-29f3-4245-a876-7d139b144dc3.png)


- Then type the following command to find information from the current directory.

```bash
$ sudo find -name i**.h???
./html/index.html
./index.html

```

### From the above example have the following meanings

- `i*` means starting with a letter `i` and can be followed by any number of characters ( * )
- `.h???` means having a surname starting with a letter `h` and followed by 3 more letters `???`
- Therefore `i*.h???`, it means files that begin with a letter. `i` with all 4 surnames and beginning with a letter `h`

## directory search

```bash 
$ find t**
tree
tree/index3.php
tree/index3.js
tree/html
tree/html/index3.html
tree/html/index.html
tree/html/index2.html
tree/index3.css
tree/index.html
```
## Searching for files and directories

```bash
$ find -type f
./index3.php
./index3.js
./html/index3.html
./html/index.html
./html/index2.html
./index3.css
./index.html
```

```bash
$ find -type d
.
./html
```
- Option `-type` refers to the type of data, so `f` the file and `d` the directory.

## Searching for files with the command `locate`

- To find a file named `index3.html` You can use the following commands because fastest way is it

```bash
$ locate index3.html
/home/vaktonik/Desktop/tree/html/index3.html
```
## Count the number of files found.

```bash
$ locate -c index.html
152
```