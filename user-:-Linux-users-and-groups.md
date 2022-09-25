In the Linux operating system, there are many commands related to `user` and `group`, for example:

## Whoami

* `whoami` This command is used to display the list of users currently running, as shown in the following example.

```bash
$ whoami
vaktonik
```

In the above example, when typing the command `whoami` The system will display a list of `user` that are using the system, which is `vaktonik`

* A command `whoami` is a command that produces the same results as a command `id -un`, where a command `id` is a command that displays the details of the user and group. `id -un` show as follows

```bash
$ id -un
vaktonik
```

## who
* `who` is a command to check `user` who are logging into the system, shown in the following example.

```bash
$ who
vaktonik :0           2022-09-25 14:44 (:0)
```

* In addition to commands, `who` you can also use commands `w` The results are shown in the following example.

```bash
$ w
 16:05:01 up  1:22,  1 user,  load average: 1,16, 1,01, 1,04
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
vaktonik :0       :0               14:44   ?xdm?  33:19   0.00s /usr/libexec/gd
```
## Count the number of users logged in to the system.

* `who --count`

## Check the date when the system was last booted.
```bash
$ who -b
         system boot  2022-09-25 14:42
```
From the above example, The system has been powered on since Sep 25, 2022