
Let's take a look at all these hives in the table below.

| Hive Name        | Contains / Key Data Points                                                                 | File Location                                                                                             |
| ---------------- | ------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| **SYSTEM**       | Services, Mounted Devices, Boot Configuration, Drivers, Hardware configurations.           | `C:\Windows\System32\config\SYSTEM`<br>`HKEY_LOCAL_MACHINE\SYSTEM`                                        |
| **SECURITY**     | Local Security Policies, Audit Policy Settings, User rights assignments.                   | `C:\Windows\System32\config\SECURITY`<br>`HKEY_LOCAL_MACHINE\SECURITY`                                    |
| **SOFTWARE**     | Installed Programs, OS Version, Autostarts (Run keys), Global Program Settings.            | `C:\Windows\System32\config\SOFTWARE`<br>`HKEY_LOCAL_MACHINE\SOFTWARE`                                    |
| **SAM**          | Usernames and Metadata, Password Hashes (LM/NTLM), Group Memberships, Account Statuses.    | `C:\Windows\System32\config\SAM`<br>`HKEY_LOCAL_MACHINE\SAM`                                              |
| **NTUSER.DAT**   | Recent Files (MRUs), User Preferences, User-specific Autostarts, Wallpaper/Theme settings. | `C:\Users\<username>\NTUSER.DAT`   <br>`HKEY_USERS\<SID> and HKEY_CURRENT_USER`                           |
| **USRCLASS.DAT** | Shellbags (folder view history), Jump Lists, User-specific File Associations.              | `C:\Users\<username>\AppData\Local\Microsoft\Windows\USRCLASS.DAT`<br>`HKEY_USERS\<SID>\Software\Classes` |
The registry contain binary files cant be read without **Registry Editor**,

### Example : 
- View Programs Run By User    : `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU`
- View Connected USB Devices : `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Enum\USBSTOR`.
## Registry Forensics

| Registry Key                                                             | Importance                                                                                                           |
| ------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist`     | It stores information on recently accessed applications launched via the GUI.                                        |
| `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\TypedPaths`     | It stores all the paths and locations typed by the user inside the Explorer address bar.                             |
| `HKLM\Software\Microsoft\Windows\CurrentVersion\App Paths`               | It stores the path of the applications.                                                                              |
| `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\WordWheelQuery` | It stores all the search terms typed by the user in the Explorer search bar.                                         |
| `HKLM\Software\Microsoft\Windows\CurrentVersion\Run`                     | It stores information on the programs that are set to automatically start (startup programs) when the users logs in. |
| `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs`     | It stores information on the files that the user has recently accessed.                                              |
| `HKLM\SYSTEM\CurrentControlSet\Control\ComputerName\ComputerName`        | It stores the computer's name (hostname).                                                                            |
| `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall`               | It stores information on the installed programs.                                                                     |

**Registry edit** can't be used in Forensic , BC  when  open it Timestamps will be modified (Evidence Integrity) ,
instead  use the [**Registry Explorer**](https://ericzimmerman.github.io/) tool.
`reg.exe save hklm\sam c:\temp\sam.hive` to save it (ithink)
1. load the files after opening **Reg Ex** 
	**Registry  Hives** can be *dirty* when connecting from kive system , mean it have incomplete transaction ,to safe load with **Reg Ex**  press `shift + open`
2. Investigate Reg Keys
	Navigate to `ROOT\ControlSet001\Control\ComputerName\ComputerName` or type computer name to display device name
	Or click **Available Bookmark**

3. 