Last updated: 30 JAN 2018 by @seanvree


## FAQ:

**1)** Why is the UI deformed with weird HTML?

- This was fixed after version 3.0. If you still have this issue, please update your install and ensure you flush browser cache. If you still see this problem, please report via the ISSUES option.  

**2)** Why does Logarr take a long time to load?

- By design, Logarr does not use a database or any applications to store your log files.  Therefore, EVERY TIME you load the Logarr UI, it must "download" all of your log files into the browser.  
- **It is imperative that you ensure your applications are rolling their logs properly.**  If that functionality is not built into the app you are using, you should contact that developer.  Srsly tho - any application that is well developed should have this functionality.  
- From our experience, Logarr starts to lag if an individual log is larger than 2MB, and starts to become unusable at 3MB.  Of course, this is heavily dependant on your environment, PHP settings, browser speed, etc. 
- We are exploring the option to add a database.  However, we want to keep this application light and compatible with all environments, therefore, it's not on the top of the to-do list. 

**3)**  Mobile browsing: May or may not work... Logarr is not designed for mobile due to the large amounts of data that is xfered.

**4)** How to add dynamically-named log files?: see https://github.com/Monitorr/logarr/issues/57