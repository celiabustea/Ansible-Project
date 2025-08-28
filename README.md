
# DevOps Summer Practice Project - SoftServe

This project was completed as part of the **Summer Practice in DevOps** at SoftServe.  
It consists of a full Ansible setup with a control node and four managed RHEL 8 virtual machines.  

## Project Overview

- **Control Node:** ansible-control.hl.local (192.168.1.133)
- **Managed Hosts:**  
  - ansible2.hl.local (proxy)  
  - ansible3.hl.local (webserver)  
  - ansible4.hl.local (webserver)  
  - ansible5.hl.local (database)  

## Tasks Completed

1. **Ansible Installation & Configuration**  
   - Installed Ansible on control node  
   - Created user `automation`  
   - Configured `/home/automation/plays/ansible.cfg` and inventory file

2. **Ad-Hoc Commands**  
   - Generated SSH keypair  
   - Created `automation` user on all inventory hosts  
   - Copied SSH keys for passwordless access  
   - Enabled `sudo` NOPASSWD for `automation`

3. **File Content / MOTD**  
   - Configured `/etc/motd` differently for each host group (proxy, webservers, database)

4. **SSH Server Configuration**  
   - Configured SSH daemon to use MOTD as banner  
   - Disabled X11Forwarding  
   - Set MaxAuthTries to 3

5. **Users and Groups**  
   - Created users with UID-based distribution (`webservers` for 1xxx, `database` for 2xxx)  
   - Added users to `wheel` group  
   - Configured shell `/bin/bash`  
   - Uploaded SSH keys  

6. **Scheduled Tasks**  
   - Configured root crontab on proxy server to log date every hour

7. **Software Repositories**  
   - Added MySQL 8.0 repository on database host  

8. **Roles - MySQL**  
   - Created role `sample-mysql`  
   - Created LVM on `/dev/sdb` and mounted `/mnt/mysql_backups`  
   - Installed MySQL community server  
   - Configured firewall and MySQL root password  
   - **Note:** Installation failed on CentOS due to missing OpenSSL dependencies (`libcrypto.so.1.1`)

9. **Roles - Apache**  
   - Created role `sample-apache`  
   - Installed httpd, mod_ssl, php  
   - Configured firewall and index.html template  

10. **Ansible Galaxy - HAProxy**  
    - Installed `geerlingguy.haproxy` role  
    - Configured load balancing for webservers (round-robin)  
    - **Note:** On ansible2, failed checksum / validate errors occurred  

11. **Software Packages**  
    - Installed tcpdump, mailx on proxy  
    - Installed lsof, mailx on database  

## Known Issues / Limitations

- MySQL installation fails on CentOS due to missing OpenSSL libraries.  
- HAProxy template validation fails on some hosts (`ansible2.hl.local`) even though HAProxy is installed.  
- Some ad-hoc SSH key copy tasks may fail if the `.ssh` folder does not exist yet.  

