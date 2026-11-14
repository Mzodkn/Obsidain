pre requirements
- Linux Fundamentals:, [Part 2](https://tryhackme.com/room/linuxfundamentalspart2), and [Part 3](https://tryhackme.com/room/linuxfundamentalspart3)
- [Linux System Hardening](https://tryhackme.com/room/linuxsystemhardening)
for fun _[Linux Log Investigations](https://tryhackme.com/r/room/linuxlogsinvestigations)_.
# Linux File System Analysis
when doing analysis to an operating system like Linux we cant trust  of any command output , because  the hacker maybe have changed the real tools like `cd , ps ,ls` with `Rootkit`
	if i run `ls` the poisoned tool will not show all the files 
	the solution  is to use the tools through  mount USB Linux 
1. the environment 
```shell-session
   inv@thm~$ export PATH=/mnt/usb/bin:/mnt/usb/sbin
   inv@thm~$ export LD_LIBRARY_PATH=/mnt/usb/lib:/mnt/usb/lib64
```
   

   to find clues first we open some files like upload file and we grep unwanted formates  .jpg  with `grep -v "jpg"` 
   after we find the malicious file `phtml` lets see HTTP the logs to see who created it
## Ownership and Permissions
after we know `www-data` user is responsible , we need to catch any additional activities have been done
often attackers like those files :
- **/tmp**: The temporary directory is writable by all users, making it a common choice.
- **/var/tmp**: Another temporary directory commonly with world write permissions.
- **/dev/shm**: The shared memory file system, which is also normally writable by all users.
`Its recommended to run ls -la on them` or use instead 
```shell-session
find / -user www-data -type f 2>/dev/null | less
```
Helpful commands:

| `find / -group GROUPNAME 2>/dev/null` | Retrieve a list of files and directories owned by a specific group.       |
| ------------------------------------- | ------------------------------------------------------------------------- |
| `find / -perm -o+w 2>/dev/null`       | Retrieve a list of all world-writable files and directories.              |
| `find / -type f -cmin -5 2>/dev/null` | Retrieve a list of files created or changed within the last five minutes. |
****
## Metadata
embedded information that describes files Providing characteristic origins and
attributes. `_Exiftool_` is our utility here
## Analysing Checksums
We can run both `md5sum` and `sha256sum` on the file to output its hash
after we get the hash go to virus-total and submit it
# Timestamps
its part of Metadata associated with the file 

- **Modify Timestamp (mtime):** Whenever a file is written to or changed  `ls -l`
- **Change Timestamp (ctime):** last time a file's **metadata** was changed.   `ls -lc`
- **Access Timestamp (atime):** when a File opened   or reed        `ls -lu`
- `stat`     To list all of them
The _atime_ will not be a reliable metric for us. because wehn performing 
exiftool we did read action
****
# Users and Groups
## Users
`/etc/passwd`
to list root users 
```shell
cat /etc/passew | cut -d : -f 1,3 | grep ':0' or ':0$' idk
```
can  a normal user have root access by his **Groups**
## Groups
`/etc/group`
some hackers favorite Groups:
- **Sudo or Whell :**  have authority to execute commands with Privileged `sudo`
- **adm :** Has read access to file sys
- **shadow :** related to managing user authentication and password Information  , can read /etc/shadow
- **disk :** almost unrestricted read and limited write access 
**To determine the groups of specific user**: `groups $USER`
**To list all groups members** `getent group $GROUP` or with GID
*****
## User Logins and Activity
- `last` excellent tool for examining user logins ,history of last logged-in users 
by reading `/var/log/wtmp`
- `lastb` for failed login attempts by reading `/var/log/btmp`
- `lastlog`  users most recent login activity ,read from `/var/log/lastlog`
	The `/var/log/auth.log` file (or `/var/log/secure`) on some distro contains records of login attempts include success or failed login
- `who` To display the currently logged in users 
- `Sudo`  The `/etc/sudoers` is particularly sensitive configuration file system
## User Directories and Files
`/Home/$USER`
**Interesting Files to look for :** 
- **.bash_history :**  Command History
- **.bashrc and .profile :** User configuration 
### SSH Files
`/.ssh`
**Public Key** we put our public key `ssh_id.pub` into `authorized_keys` to access without password 
**Private Key**

*****
## Binaries and Executables
### Identifying Suspicious Binaries
we can use find command to find all executable commands : `Recommend to add additional parameters to limit the scobe`
```shell
find / -type f -executable 2> /dev/null
find / -type f 2>/dev/null #for root use
```
teh n we will view metadata 
### Strings
extracting human-readable strings from binary files.
## Debsums
`debsums` automatically compares the MD5 checksums of files installed from Debian packages

## Binary Permissions
```shell-session
find / -perm -u=s -type f 2>/dev/null
```
python and any SUID binaries in the `/tmp` or `/var/tmp` directory stand out

```shell-session
/usr/bin/python3.8 -c 'import os; os.execl("/bin/sh", "sh", "-p", "-c", "cp /bin/bash /var/tmp/bash && chown root:root /var/tmp/bash && chmod +s /var/tmp/bash")'
```
### Privilege esc
https://github.com/DominicBreuker/pspy.git
## Rootkits search more 
malicious set of tools or software designed to gain administrator-level while remaining undetected by the system and exfiltrate sensitive information
### Chkrootkit [Chkrootkit (Check Rootkit)](https://www.chkrootkit.org/) i
used to examine the files system for rootkits. `chkrootkit`

- scan the signature 
- show manipulation signs  editing for ls 
- scan Promiscuous Mode:
- , but it may not catch all types of rootkits

[RKHunter (Rootkit Hunter)](https://rkhunter.sourceforge.net/) is another helpful tool designed to detect and remove rootkits . more comprehensive and feature-rich rootkit


```shell-session
sudo rkhunter -c -sk
```

check out the [Bulletproof Penguin](https://tryhackme.com/jr/bppenguin)
be sure to attempt the [Tardigrade](https://tryhackme.com/jr/tardigrade) challenge!