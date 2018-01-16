Last updated: 15 JAN 2018 by @seanvree


## FAQ:

**1)** Why is the UI deformed with weird HTML?

- programs include raw HTML in their log files (which they should not).  This HTML is then passed to the Logarr UI via the log file.  We are working on this. Please see https://github.com/Monitorr/logarr/issues/8

- A quick fix is to roll that log manually.  If it keeps happening, move that logging application in the Logarr config (/assets/config/config.php) to the END of the list of your logs. 

**2)** Why does Logarr take a long time to load?

- By design, Logarr does not use a database or any applications to store your log files.  Therefore, EVERY TIME you load the Logarr UI, it must "download" all of your log files into the browser.  
- **It is imperative that you ensure your applications are rolling their logs properly.**  If that functionality is not built into the app you are using, you should contact that developer.  Srsly tho - any application that is well developed should have this functionality.  
- From our experience, Logarr starts to lag if an individual log is larger than 2MB, and starts to become unusable at 3MB.  Of course, this is heavily dependant on your environment, PHP settings, browser speed, etc. 
- We are exploring the option to add a database.  However, we want to keep this application light and compatible with all environments, therefore, it's not on the top of the to-do list. 

**3)**  Mobile browsing: May or may not work... not designed for mobile due to the large amounts of data that is xfered.

**4)** How to add dynamically-named log files?: see https://github.com/Monitorr/logarr/issues/57