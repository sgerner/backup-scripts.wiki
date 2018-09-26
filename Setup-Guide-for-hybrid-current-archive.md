# Frequent website, server configuration, and database cloud backup. Periodic archive cloud backup.
This guide is for the hybrid-current+archive script. It is a minor extension of backup-webdir+database that adds support for multiple directories and continuous file system backup, in addition to the archive snapshots in the other script.

This script will dump a MySQL / MariaDB database and backup several directories to a remote location each time the script is run. It will also create an archival snapshot of the monitored directories and database, periodically upload them to a cloud provider, and prune excess archives. My idea was to provide a daily real-time copy of our company website and ordering platform, associated database, and server configuration files to allow easy restoration of my site in case something catastrophic happened to our server hardware. I also wanted to ensure this near real-time copy only required sending changed files, rather than the entire site.

I also wanted to create easy to restore snapshots in case we messed up anything on the server (there's always that one guy who breaks everything...), but only periodically upload those to the cloud to save on storage costs.

I recommend setting a cron job to run the script daily.

# Continuous Backup Alternative
Rather than using cron to initiate backups daily, you can use incrontab or inotify to initiate backups on changes to the file system. This will ensure a continuous current file system on a remote machine. You will want to tweak the script to only create the daily archives if 1 day has passed since the last archive was generated. Without further modifications, you run the risk of your database (if you have one) getting out of sync with the current state of your file structure. 

# Archive Alternative
You can disable the archive section by leaving rcloneArchiveFrequency variable empty. Instead of backing up full archival snapshots of your monitored directories and database, you can enable version control in your remote machine (available as a standard option in most cloud providers). This was you can keep a certain number of old copies on your server. It should use less storage space in many situations; however, restoring back to a specific point in time will be more difficult.

# Block Based Solutions
There are some great and more robust alternatives out there using block-based solutions. This wasn't ideal for our purposes, but having a central database to record file changes and breaking files into small blocks is far more efficient.

Check out [Duplicati](https://www.duplicati.com/) and [Borg Backup](https://borgbackup.readthedocs.io/en/stable/#) to name a couple.

# Dependencies
[Rclone](https://rclone.org/) for remote backup (optional)
[MySQL](https://www.mysql.com/) or [MariaDB](https://mariadb.org/) for database backup (optional)

This should run fine on OS X and BSD, but you may have to tweak how the tar is created in line 76

# Setup Instructions
## 1. Setup rclone
[Rclone](https://rclone.org/) is a command line program to sync files and directories to and from 35+ cloud services (E.g. Amazon S3, Google Cloud Storage, Microsoft Azure). It's broadly inspired by rsync, super fast, and easy to use.

[Installation](https://rclone.org/install/) is easy. I'd recommend the script method at the top of the page.

## 2. Upload script
Download hybrid-current+archive and upload to your server. These instructions assume you are uploading to /root; however, anywhere will do. Just update the directory in step 5 so cron knows where to look.

## 3. Change variables
Located at the top of the script. Please note, your MySQL password is hardcoded into this script. Please use caution and make sure the script is not publically accessible!
If you do not want to setup a remote backup option, just leave the rclone variables blank at the top of the script.
If you do not use MySQL / MariaDB (e.g. static website or SQLite), just leave the database variables blank.

From the command line you can:
```
cd DIR_YOU_PUT_SCRIPT_IN
nano hybrid-current+archive
```
Save and close the file (e.g. ctrl+x and y for nano). 

## 4. Make script executable
```
sudo chmod a+x /PATH/TO/SCRIPT/hybrid-current+archive
```

## 5. Add cron job
```
sudo nano crontab -e
```
Then set a time to run the script (this example runs daily at 3:07AM, because we have little traffic on our site that time of day and no other cron jobs running at the random 7 min interval after the hour). Be sure to update the directory to wherever you uploaded your script (this example uses /root/backup-website+database).
```
7 3 * * * /root/hybrid-current+archive >/dev/null 2>&1
```
Save and close the file (e.g. ctrl-x and y for nano). You do not need to reload cron after saving. It will automatically detect changes.

## 6. All Done
Everything should run automatically according to your cron schedule.