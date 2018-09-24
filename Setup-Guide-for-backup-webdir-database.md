# Backup Website and Database to remote Cloud Provider
This guide is for the backup-webdir+database script.

This script is a quick and easy way to backup a single directory and MySQL or MariaDB database. It was largely created as an easy way to backup a Ghost Blog. The script dumps a copy of the current database, archives the directory and database dump into a tar.gz, and then backups up those archives periodically to a remote server. The script then cleans up old archives. I recommend setting a cron job to run the script daily.

# Dependencies
[Rclone](https://rclone.org/) for remote backup (optional)
[MySQL](https://www.mysql.com/) or [MariaDB](https://mariadb.org/) for database backup (optional)

# Setup Instructions
## 1. Setup rclone
[Rclone](https://rclone.org/) is a command line program to sync files and directories to and from 35+ cloud services (E.g. Amazon S3, Google Cloud Storage, Microsoft Azure). It's broadly inspired by rsync, super fast, and easy to use.

[Installation](https://rclone.org/install/) is easy. I'd recommend the script method at the top of the page for Linux/macOS/BSD.

## 2. Upload script
Download backup-webdir+database and upload to your server. These instructions assume you are uploading to /root; however, anywhere will do. Just update the directory in step 5 so cron knows where to look.

## 3. Change variables
Located at the top of the script. Please note, your MySQL password is hardcoded into this script. Please use caution and make sure the script is not publically accessible!
If you do not want to setup a remote backup option, just leave the rclone variables blank at the top of the script.
If you do not use MySQL / MariaDB (e.g. static website or SQLite), just leave the database variables blank.

From the command line you can:
```
cd DIR_YOU_PUT_SCRIPT_IN
nano backup-webdir+database
```
Save and close the file (e.g. ctrl+x and y for nano). 

## 4. Make script executable
```
sudo chmod a+x /PATH/TO/SCRIPT/backup-webdir+database
```

## 5. Add cron job
```
sudo nano crontab -e
```
Then set a time to run the script (this example runs daily at 3:07AM, because we have little traffic on our site that time of day and no other cron jobs running at the random 7 min interval after the hour). Be sure to update the directory to wherever you uploaded your script (this example uses /root/backup-website+database).
```
7 3 * * * /root/backup-webdir+database >/dev/null 2>&1
```
Save and close the file (e.g. ctrl-x and y for nano). You do not need to reload cron after saving. It will automatically detect changes.

## 6. All Done
Everything should run automatically according to your cron schedule.