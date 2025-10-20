# Automated System Maintenance Scripts

This project contains a suite of automated shell scripts designed for system management, performance monitoring, user updates, and AWS resource tracking. The included crontab configuration ensures these scripts run automatically every day at midnight (12:00 AM) and log their outputs for easy review.

---

## Overview

The scripts included in this project help automate key administrative tasks:
- Archiving old or unused project data.
- Monitoring system RAM usage.
- Managing and updating user-related configurations.
- Monitoring AWS resource utilization and performance.

A cron scheduler is configured to execute these scripts daily, maintaining system efficiency and reliability.

---

## Included Files

| File Name | Description |
|------------|--------------|
| `archive_project.sh` | Automates the process of archiving projects to optimize storage and maintain clean directories. |
| `ram_monitoring.sh` | Monitors system memory usage and logs real-time statistics to ensure server health. |
| `user-make-updated.sh` | Handles user management by updating configurations and checking for inconsistencies. |
| `aws_resource_monitoring.sh` | Monitors key AWS resource metrics such as EC2, S3, and billing data for usage insights. |
| `crontab.txt` | Defines the schedule for daily automatic execution of the scripts and logging of results. |

---

## Script Descriptions

### archive_project.sh
This script scans designated project directories for old or unused files and archives them into compressed backups. It helps maintain disk space efficiency and provides easy retrieval of old project data. Logging ensures every operation can be reviewed if necessary.

### ram_monitoring.sh
The RAM monitoring script collects current memory usage statistics using system tools such as `free` or `vmstat`. It generates a daily log summarizing:
- Total memory available.
- Memory used and free.
- Potential memory warnings or thresholds exceeded.  
This allows administrators to proactively detect performance issues.

### user-make-updated.sh
This is the most comprehensive script in the suite. It manages system user data by:
- Syncing or creating new user accounts from a defined source.
- Updating permissions or roles as needed.
- Removing inactive or deprecated users.  
The script includes validation steps to ensure secure and consistent user management.

### aws_resource_monitoring.sh
This script connects to AWS using the AWS CLI or relevant APIs to collect and report on:
- EC2 instance statuses and uptime.
- S3 storage usage.
- Estimated billing or resource costs.  
The data helps administrators monitor cloud resource utilization and costs effectively.

---

## Cron Job Configuration

The `crontab.txt` file contains entries that automatically run these scripts every day at **12:00 AM**, saving both normal and error outputs to dedicated log files.  
Example cron configuration:

```
0 0 * * * /path/to/archive_project.sh > /path/to/archive_project.log 2>&1
0 0 * * * /path/to/ram_monitoring.sh > /path/to/ram_monitoring.log 2>&1
0 0 * * * /path/to/user-make-updated.sh > /path/to/user-make-updated.log 2>&1
0 0 * * * /path/to/aws_resource_monitoring.sh > /path/to/aws_resource_monitoring.log 2>&1
```

Replace `/path/to/` with the actual directory where the scripts and log files are located.

---

## Usage Instructions

1. **Place the scripts** in your server directory, such as `/usr/local/bin/maintenance_scripts/`.
2. **Make all scripts executable**:
   ```
   chmod +x *.sh
   ```
3. **Install the cron jobs**:
   ```
   crontab crontab.txt
   ```
4. **View logs** after each run in their respective log files:
   - `archive_project.log`
   - `ram_monitoring.log`
   - `user-make-updated.log`
   - `aws_resource_monitoring.log`

---

## Maintenance Notes
- Verify your system has required dependencies (AWS CLI, Linux utilities like `tar`, `awk`, and `free`).
- Periodically check log file sizes and rotate them if necessary.
- Update the scripts or crontab schedule as needed to match system requirements.

---

## Author
**Yadnesh Raut**  

