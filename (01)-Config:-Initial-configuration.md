Last updated: 15 JAN 2018 by @seanvree


## Configuration:


**1)** Clone/download repository to your webserver (Suggested Sub DIR eg c:\ngix\www\logarr)

**2)** Edit the following values in `/assets/config/config.php`:

a.  Site Title
```
'title' => 'Logarr',
```

b.  Timezone
```
'timezone' => 'UTC',
```
- Timezone note 1: if on Linux, the timezone script will automatically select your timezone
- timezone note 2: if on Windows, set the timezone. I.E.'America/Los_Angeles'. Reference Here: http://php.net/manual/en/timezones.php

c. Time Refresh interval: Time display update interval (in milliseconds)
```
'rftime' => '5000',
```

d.  Log Auto-Update interval: Log auto-update interval (in milliseconds) when enabled via toggle switch in UI.
```
'rflog' => '30000',
```
- rflog note 1: Set this value with the size of your logs as a deciding factor. If set too low (below ~10000ms), your browser will crash.
- rflog note 2: During log update, the browser will have NO response. 

e. Logs:  Input log paths: input PATH to your LOG files where indicated. 
```
    "Sonarr" => 'C:\ProgramData\nzbdrone\logs\sonarr.txt',
    "Radarr" => 'C:\ProgramData\Radarr\logs\radarr.txt',
    "PHP" => 'C:\php\7.1\logs\php.log',
```
- Logs note 1: Path locations are CASE SENSITIVE in a Windows environment
- Logs note 2: Ensure correct permissions are set on the target log file
- Ensure the logging applications' settings are set to "roll over/refresh" the log files at regular intervals. Depening on your enviroment, large log files could cause your webserver to crash.
- If this page is exposed to your WAN, check the logging applications' settings for senstive data within logs

**3.**  Browse to localhost/logarr/index.php