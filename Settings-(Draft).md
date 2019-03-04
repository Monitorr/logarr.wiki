
***

### Dynamic Paths ###:
If an application creates multiple versions of log files and you want to always display the latest, then you can use this feature. For example when an application creates the following files:
```
- C:\logs\log20170201.txt
- C:\logs\log20170202.txt
- C:\logs\log20170203.txt\
```

- The `*` represents the dynamic part in the path.

- Set the path to `C:\logs\log*.txt`, and Logarr will automatically detect which log file has been last modified. 

- NOTE:  PHP must have READ privileges for the parent directory and ALL files within. 

***
