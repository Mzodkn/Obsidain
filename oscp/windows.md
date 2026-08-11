
| NTFS            | New Technology File System       |
| --------------- | -------------------------------- |
| **FAT16/FAT32** | **File Allocated Table**         |
| **HPFS**        | **High Performance File System** |

ADS Alternate Data Stream
allows the file to contain more than one stream of data
- EX
the host file is : normal.txt , we want to hide a malicious file called: malicious.exe
the command `type malicious.exe > normal.txt:new_name` 
the file seems normal in WExplorer 
but NTFS has tow streams :
	- `normal.txt:$\text{DATA}$` the normal file
	- `normal.txt:$new_name` the malicious file 
while discovering standard tools fail, but PowerSHell can revel it
`Get-Item -Path .\beach_photo.jpg -Stream *`
- environmen variables
		`_Environment variables store information about the operating system environment. This information includes details such as the operating system path, the number of processors used by the operating system, and the location of temporary folders_ "`
mc server OP dosn't show startup programs in 

https://tryhackme.com/room/windowseventlogs
and window powershell

