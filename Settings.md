
***

### Dynamic Paths ###
If an application creates multiple versions of log files and you want to always display the latest, then you can use this feature. For example when an application creates the following files:
- `C:\logs\log20170201.txt`
- `C:\logs\log20170202.txt`
- `C:\logs\log20170203.txt`\

You can set the path to `C:\logs\log*.txt`, then the script will automatically detect which log file is the file that is currently in use. The `*` represents the dynamic part in the path.

NOTE:  PHP must have READ privileges for the parent directory and ALL files within. 

***
