## Top

The top command allows the user to monitor processes and system resources by showing which processes are running and which processes are using too much of the machine's resources. will be ordered to stop (kill) the work

```bash
$ top
```
![Screenshot from 2022-09-25 02-37-34](https://user-images.githubusercontent.com/104096298/192121017-a0892963-3fb1-4e42-a9bf-9faf16805692.png)

- To exit the program `top` This can be done by pressing the button `q`

## kill process

when using the command `top` and know which process you want to delete, for example, you want to delete a process that uses the command (COMMAND) top, whose process number (PID) is 589708

- To delete PID 589708, you can do it by typing the following command.

```bash
$ kill 589708
```
- `kill` The following command `PID` is to stop the PID.

## find process ID

- To find processes that are currently running on the system can use the command `pidof`
- For example, if you want to search for `chrome` processes, you can search by

```bash
$ pidof chrome
```
The result is

```bash
606278 578478 436776 373093 303624 210940 210919 210867 210801 210765 210752 210747 161827 153034 153024 153023 153000 152993 152992 152976
```
- From the results, it shows that there are 5 processes chrome program. If you want to delete the process, you can do as follows:

```bash
$ kill 606278
```
- The kill 606278 command instructs the process ID of 606278 to stop.
