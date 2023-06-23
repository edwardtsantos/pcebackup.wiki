# Overview 
The pcebackup.sh is a bash script to backup PCE policy and traffic database.

# Syntax
> `Usage: pcebackup.sh -d <directory location> -b [policydb|trafficdb|sc_data_dump|all] [-r retention_period ] [-u remote_user ] [-h remote_host] [-p remote_path ]`

>   `-d PCE backup direction location`
>   `-r Database backup retention period`
>       `Default is 7 days`
>   `-m [true|false]`
>      `Backup only on master database node`
>   `-b [policydb|trafficdb|sc_data_dump|all]`
>   `where:`
>     `policydb => backup policy database`
>     `trafficdb => backup traffic database`
>     `all => backup policy and traffic database`

>   `Optional: [SCP backup file(s) to remote host]`
>   `**** SSH key authentication is required ****`
>   `-i SSH key file.`
>      `Default is ~/.ssh/id_rsa`
>   `-u SCP remote user`
>   `-h SCP remote host`
>   `-p SCP remote destination path`

# Command Examples 
### To backup policy and traffic database with 5 days retention
pcebackup.sh -d /pcebackup -b all -r 5 

### To backup only the traffic database with default retention
pcebackup.sh -d /pcebackup -b trafficdb 

### To run backup only on master database node
pcebackup.sh -d /pcebackup -b all -m true

### To backup traffic and policy database and copy the files to remote host
pcebackup.sh -d /pcebackup -b all -u root -h remotehost -p /pcebackup

Note: The ssh key authentication needs to be setup prior to running the script

# Log Output Example
./pcebackup.sh -d /var/lib/illumio-pce/backup -r 2 -b all -u root -h pcesb-data1 -p /var/lib/illumio-pce/backup
Reading /etc/illumio-pce/runtime_env.yml.
Reading /etc/illumio-pce/runtime_env.yml.
Reading /etc/illumio-pce/runtime_env.yml.

2020-09-04 14:57:06 INFO Starting pcebackup.sh Database Backup
2020-09-04 14:57:06 INFO PCE Version : 20.1.0-17339
2020-09-04 14:57:06 INFO Redis Server: 192.168.101.244
Reading /etc/illumio-pce/runtime_env.yml.
Reading /etc/illumio-pce/runtime_env.yml.
2020-09-04 14:57:10 INFO Dumpfile: /var/lib/illumio-pce/backup/pcebackup.20.1.0-17339.policydb.pcesb-data0.dbdump.20200904.145657
2020-09-04 14:57:10 INFO Backing up the policy database
Reading /etc/illumio-pce/runtime_env.yml.
2020-09-04 14:57:36 INFO Completed database backup
2020-09-04 14:57:36 INFO Dumpfile: /var/lib/illumio-pce/backup/pcebackup.20.1.0-17339.trafficdb.pcesb-data0.dbdump.20200904.145657
2020-09-04 14:57:36 INFO Backing up the traffic database
Reading /etc/illumio-pce/runtime_env.yml.
2020-09-04 14:57:39 INFO Completed database backup
2020-09-04 14:57:39 INFO SCPing to remote host pcesb-data1
2020-09-04 14:57:39 INFO scp -i /root/.ssh/id_rsa /var/lib/illumio-pce/backup/pcebackup.20.1.0-17339.policydb.pcesb-data0.dbdump.20200904.145657 root@[pcesb-data1:/var/lib/illumio-pce/backup/](http://pcesb-data1/var/lib/illumio-pce/backup/).
pcebackup.20.1.0-17339.policydb.pcesb-data0.dbdump.20200904.145657 100% 699KB 698.7KB/s 00:00
2020-09-04 14:57:39 INFO SCPing to remote host pcesb-data1
2020-09-04 14:57:39 INFO scp -i /root/.ssh/id_rsa /var/lib/illumio-pce/backup/pcebackup.20.1.0-17339.trafficdb.pcesb-data0.dbdump.20200904.145657 root@[pcesb-data1:/var/lib/illumio-pce/backup/](http://pcesb-data1/var/lib/illumio-pce/backup/).
pcebackup.20.1.0-17339.trafficdb.pcesb-data0.dbdump.20200904.145657 100% 600KB 600.3KB/s 00:00
2020-09-04 14:57:40 INFO Cleaning up files older than 2 day(s)
2020-09-04 14:57:40 INFO Completed pcebackup.sh Database Backup

### To backup Supercluster data and copy the files to remote host
./pcebackup.sh -d /backup -b sc_data_dump -h gc-data0.internal.local -u root -p /backup
Note: The ssh key authentication needs to be setup prior to running the script
Log Output Example
# ./pcebackup.sh -d /backup -b sc_data_dump -h gc-data0.internal.local -u root -p /backup
Reading /etc/illumio-pce/runtime_env.yml.
Reading /etc/illumio-pce/runtime_env.yml.
Reading /etc/illumio-pce/runtime_env.yml.

2022-08-24 15:17:19 INFO Starting pcebackup.sh Database Backup
2022-08-24 15:17:19 INFO PCE Version : 21.5.31-4
2022-08-24 15:17:19 INFO Redis Server: 192.168.101.193
Reading /etc/illumio-pce/runtime_env.yml.
Reading /etc/illumio-pce/runtime_env.yml.
2022-08-24 15:17:29 INFO Data Node is Master Database Node
2022-08-24 15:17:29 INFO Dumpfile: /backup/[pcebackup.21.5.31-4.master.supercluster-data-dump.sc](http://pcebackup.21.5.31-4.master.supercluster-data-dump.sc/)-data0.dbdump.20220824.151704
2022-08-24 15:17:29 INFO Backing up the Supercluster data dump
Reading /etc/illumio-pce/runtime_env.yml.
2022-08-24 15:17:37 INFO Completed database backup
2022-08-24 15:17:37 INFO SCPing to remote host gc-data0.internal.local
2022-08-24 15:17:37 INFO scp -i /root/.ssh/id_rsa /backup/[pcebackup.21.5.31-4.master.supercluster-data-dump.sc](http://pcebackup.21.5.31-4.master.supercluster-data-dump.sc/)-data0.dbdump.20220824.151704 [root@gc-data0.internal.local](mailto:root@gc-data0.internal.local):/backup/.
[pcebackup.21.5.31-4.master.supercluster-data-dump.sc](http://pcebackup.21.5.31-4.master.supercluster-data-dump.sc/)-data0.dbdump.20220824.151704                                                                         100%   20KB   5.4MB/s   00:00
2022-08-24 15:17:37 INFO Cleaning up files older than 7 day(s)
2022-08-24 15:17:37 INFO Completed pcebackup.sh Database Backup


# Cronjob Setup Examples
###setup cronjob to backup policydb running daily at 10PM
0 22 * * * /root/scripts/pcebackup.sh -d /pcebackup -r 10 -b policydb > /tmp/pcebackup.sh.out.policydb 2>&1

###setup cronjob to backup trafficdb every Sunday at 10:30PM
30 22 * * 0 /root/scripts/pcebackup.sh -d /pcebackup -r 10 -b trafficdb > /tmp/pcebackup.sh.trafficdb.out 2>&1

###setup cronjob to backup policy and traffic database and copy dump files to remote host
0 22 * * * /root/scripts/pcebackup.sh -d /pcebackup -r 10 -b all -u root -h remotehost -p /pcebackup  > /tmp/pcebackup.sh.out 2>&1
